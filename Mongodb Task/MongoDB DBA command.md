# MongoDB DBA Cheat Sheet

Day-to-day `mongosh` commands for monitoring, troubleshooting and administration
(MongoDB 7.0 / 8.0, replica set).

> ⚠️ **Never commit passwords or IPs.** Always use `-p` with no value so
> `mongosh` prompts for the password and nothing lands in shell history.

## Table of Contents

1. [Connect](#1-connect)
2. [Server and connection info](#2-server-and-connection-info)
3. [Connections: active vs idle](#3-connections-active-vs-idle)
4. [Long-running and slow operations](#4-long-running-and-slow-operations)
5. [Find the culprit queries](#5-find-the-culprit-queries)
6. [Basic CRUD](#6-basic-crud)
7. [Databases and collections](#7-databases-and-collections)
8. [Indexes](#8-indexes)
9. [Replica set](#9-replica-set)
10. [User management](#10-user-management)
11. [Backup, restore, import, export](#11-backup-restore-import-export)
12. [Performance tools](#12-performance-tools)
13. [Sharding](#13-sharding)
14. [Maintenance](#14-maintenance)
15. [GridFS usage reports](#15-gridfs-usage-reports)
16. [Shell helpers](#16-shell-helpers)

---

## 1. Connect

```bash
mongosh -u root -p --authenticationDatabase admin
```

## 2. Server and connection info

```javascript
db.runCommand({ connectionStatus: 1 })     // who am I, what roles
db.hostInfo()                              // host, OS, memory, CPU
db.serverStatus().connections              // current / available / totalCreated
db.serverCmdLineOpts().parsed.storage      // data directory (dbPath) and storage config
```

**WiredTiger cache rule of thumb:** the default cache size is
`50% of (RAM - 1 GB)`, or 256 MB, whichever is larger.

Find the on-disk file for a collection:

```javascript
use mydb
var stats = db.mycol.stats()
stats.wiredTiger.uri
// statistics:table:collection-5-626293768203557661
// -> file is collection-5-626293768203557661.wt in dbPath
```

## 3. Connections: active vs idle

**Count of active vs idle connections**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: true, truncateOps: false } },
  { $match: { client: { $exists: true } } },
  { $group: { _id: "$active", count: { $sum: 1 } } }
])
```

**Idle connections per client IP**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: true } },
  { $match: { client: { $exists: true }, active: false } },
  { $group: {
      _id: { $arrayElemAt: [{ $split: ["$client", ":"] }, 0] },
      idle: { $sum: 1 }
  } },
  { $sort: { idle: -1 } }
])
```

**Active operations per client IP**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false } },
  { $match: { client: { $exists: true }, active: true } },
  { $group: {
      _id: { $arrayElemAt: [{ $split: ["$client", ":"] }, 0] },
      active_ops: { $sum: 1 }
  } },
  { $sort: { active_ops: -1 } }
])
```

## 4. Long-running and slow operations

**All active operations**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false, truncateOps: false } },
  { $match: { active: true } },
  { $project: { _id: 0, opid: 1, host: 1, client: 1, ns: 1, secs_running: 1, command: 1 } }
])
```

**Running longer than 5 seconds (user databases only)**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false, idleCursors: false, truncateOps: false } },
  { $match: {
      active: true,
      secs_running: { $gt: 5 },                       // change threshold as needed
      client: { $exists: true },                      // internal/replication threads have no client
      op: { $in: ["query", "update", "insert", "remove", "command"] },  // excludes getmore (oplog tailing)
      ns: { $not: /^(local|admin|config)\./ },        // excludes oplog and system DBs
      desc: { $not: /^(rsSync|repl|ReplBatcher|OplogApplier|SyncSourceFeedback|TTLMonitor)/ }
  } },
  { $project: { _id: 0, opid: 1, host: 1, client: 1, appName: 1, ns: 1, secs_running: 1, command: 1 } },
  { $sort: { secs_running: -1 } }
])
```

**Print them with `currentOp`**

```javascript
db.currentOp({
  active: true,
  secs_running: { $gt: 5 },
  ns: { $not: /^(local|admin|config)\./ },
  op: { $in: ["query", "update", "insert", "remove", "command"] },
  client: { $exists: true }
}).inprog.forEach(op => printjson({
  opid: op.opid, client: op.client, ns: op.ns, secs: op.secs_running, query: op.command
}))
```

**Count only**

```javascript
const ops = db.currentOp({
  active: true,
  secs_running: { $gt: 5 },
  ns: { $not: /^(local|admin|config)\./ },
  op: { $in: ["query", "update", "insert", "remove", "command"] },
  client: { $exists: true }
}).inprog;

print("Count: " + ops.length);
```

**Export slow operations to CSV**

```bash
mongosh -u root -p --authenticationDatabase admin --quiet --eval '
const esc = v => "\"" + String(v === undefined ? "" : v).replace(/"/g, "\"\"") + "\"";
print("opid,client,ns,secs_running,query");
db.currentOp({
  active: true,
  secs_running: { $gt: 5 },
  ns: { $not: /^(local|admin|config)\./ },
  op: { $in: ["query", "update", "insert", "remove", "command"] },
  client: { $exists: true }
}).inprog.forEach(op => print([op.opid, op.client, op.ns, op.secs_running, JSON.stringify(op.command)].map(esc).join(",")))
' > slow_ops.csv
```

> If the password prompt does not appear with output redirected, use a
> connection string with a prompted password or a credentials file instead.

**Kill an operation** (use with care)

```javascript
db.killOp(<opid>)
```

## 5. Find the culprit queries

**Step 1: group active ops by collection, command and plan**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false } },
  { $match: { active: true, client: { $exists: true }, ns: { $not: /^(local|admin|config)\./ } } },
  { $group: {
      _id: {
        ns: "$ns",
        cmd: { $arrayElemAt: [{ $map: { input: { $objectToArray: "$command" }, as: "c", in: "$$c.k" } }, 0] },
        plan: "$planSummary"
      },
      ops: { $sum: 1 },
      max_secs: { $max: "$secs_running" },
      avg_secs: { $avg: "$secs_running" }
  } },
  { $sort: { ops: -1 } },
  { $limit: 15 }
])
```

**Step 2: look at the actual slow queries**

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false, truncateOps: false } },
  { $match: { active: true, client: { $exists: true }, secs_running: { $gt: 3 }, ns: { $not: /^(local|admin|config)\./ } } },
  { $project: { _id: 0, opid: 1, client: 1, appName: 1, ns: 1, secs_running: 1, planSummary: 1, docsExamined: 1, numYields: 1, command: 1 } },
  { $sort: { secs_running: -1 } },
  { $limit: 5 }
])
```

**Step 3: check for queueing inside MongoDB**

```javascript
db.serverStatus().globalLock.currentQueue
db.serverStatus().wiredTiger.concurrentTransactions   // 4.x to 6.x only
db.serverStatus().queues.execution                    // 7.0+
```

**Step 4: one sample COLLSCAN per client IP and collection** (shows the filter and sort)

```javascript
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleConnections: false, truncateOps: false } },
  { $match: { active: true, client: { $exists: true }, planSummary: "COLLSCAN", ns: { $not: /^(local|admin|config)\./ } } },
  { $group: {
      _id: {
        client_ip: { $arrayElemAt: [{ $split: ["$client", ":"] }, 0] },
        ns: "$ns"
      },
      ops: { $sum: 1 },
      max_secs: { $max: "$secs_running" },
      sample_filter: { $first: "$command.filter" },
      sample_sort: { $first: "$command.sort" }
  } },
  { $sort: { ops: -1 } }
])
```

## 6. Basic CRUD

**Insert**

```javascript
db.users.insertOne({ name: "Alice", age: 25 })

db.users.insertMany([
  { name: "Bob", age: 30 },
  { name: "Charlie", age: 35 }
])
```

**Read**

```javascript
db.users.find()                            // all documents
db.users.find({ age: { $gt: 30 } })        // filter
db.users.findOne({ name: "Alice" })        // single document
```

> `mongosh` pretty-prints by default, so `.pretty()` is not needed.

**Update**

```javascript
db.users.updateOne({ name: "Bob" }, { $set: { age: 31 } })
db.users.updateMany({ age: { $gt: 30 } }, { $inc: { age: 1 } })
```

**Delete**

```javascript
db.users.deleteOne({ name: "Charlie" })
db.users.deleteMany({ age: { $lt: 28 } })
```

**Aggregation**

```javascript
db.users.aggregate([
  { $match: { age: { $gt: 25 } } },
  { $group: { _id: "$age", count: { $sum: 1 } } }
])
```

**Bulk operations**

```javascript
db.users.bulkWrite([
  { insertOne: { document: { name: "Tom", age: 40 } } },
  { updateOne: { filter: { name: "Alice" }, update: { $set: { age: 28 } } } }
], { ordered: false })
```

**Counting**

```javascript
db.users.countDocuments()                  // accurate, scans
db.users.estimatedDocumentCount()          // fast, from metadata
```

## 7. Databases and collections

```javascript
show dbs                                   // list databases
use mydb                                   // switch database
show collections                           // list collections
db.getName()                               // current database

db.createCollection("products")
db.products.renameCollection("items")
db.products.drop()                         // drops the collection
db.dropDatabase()                          // DROPS THE CURRENT DATABASE

db.stats()                                 // database size and counts
db.users.stats()                           // collection size and counts
```

## 8. Indexes

```javascript
db.users.getIndexes()
db.users.createIndex({ email: 1 }, { unique: true })
db.users.dropIndex("email_1")
db.users.explain("executionStats").find({ age: { $gt: 25 } })
```

> `reIndex()` is deprecated and only works on standalone servers. On a replica
> set, drop and recreate the index (or do a rolling index build) instead.

## 9. Replica set

```javascript
rs.status()                                // health of all members
rs.conf()                                  // current configuration
rs.initiate()                              // start a replica set
db.hello()                                 // role of current node (replaces isMaster)
db.getReplicationInfo()                    // oplog size and window
rs.printSecondaryReplicationInfo()         // replication lag per secondary
```

**Compact member state overview**

```javascript
rs.status().members.map(m => ({ name: m.name, state: m.stateStr }))
```

**Add and remove members**

```javascript
rs.add("host:27017")                       // simple add

rs.add({                                   // voting member with custom priority
  host: "host:27017",
  priority: 0.5
})

rs.add({                                   // non-voting member: priority MUST be 0
  host: "host:27017",
  priority: 0,
  votes: 0
})

rs.remove("host:27017")
```

**Common error**

```
InvalidReplicaSetConfig ... priority must be 0 when non-voting (votes:0)
```

A member with `votes: 0` must also have `priority: 0`. Either make it a normal
voting member (`votes: 1`) or set `priority: 0`.

**Step down the primary**

```javascript
rs.stepDown(60)
```

**Member states**

| State | Meaning |
|---|---|
| `PRIMARY` | Accepts reads and writes |
| `SECONDARY` | Replicates data, can serve reads if allowed |
| `STARTUP` | Node just started, loading config |
| `STARTUP2` | Initial sync or building indexes |
| `RECOVERING` | Not ready to serve reads (catching up or maintenance) |
| `ARBITER` | Votes only, holds no data |
| `ROLLBACK` | Undoing writes to match the primary |
| `DOWN` | Unreachable from other members |
| `UNKNOWN` | State not yet known by this member |
| `REMOVED` | Removed from the replica set |

## 10. User management

```javascript
use admin

db.createUser({
  user: "dba",
  pwd: passwordPrompt(),                   // prompts, nothing stored in history
  roles: [{ role: "userAdminAnyDatabase", db: "admin" }]
})

db.auth("dba", passwordPrompt())
db.changeUserPassword("dba", passwordPrompt())
```

**Dedicated backup user** (use the built-in `backup` role, not `readWrite`)

```javascript
use admin

db.createUser({
  user: "backupUser",
  pwd: passwordPrompt(),
  roles: [{ role: "backup", db: "admin" }]
})
```

## 11. Backup, restore, import, export

**Full instance backup**

```bash
mongodump -u root -p --authenticationDatabase admin --out=/data/mongodb_backup_$(date +%d%m%Y)
```

**Single database**

```bash
# Creates /backup/mydb/mydb/*.bson
mongodump -u root -p --authenticationDatabase admin --db=mydb --out=/backup/mydb

# Restore
mongorestore -u root -p --authenticationDatabase admin --db=mydb /backup/mydb/mydb

# Restore and replace existing collections
mongorestore -u root -p --authenticationDatabase admin --drop --db=mydb /backup/mydb/mydb
```

**Export and import JSON**

```bash
# Export (add --jsonArray if you want a single JSON array)
mongoexport -u root -p --authenticationDatabase admin \
  --db=mydb --collection=users --jsonArray --out=users.json

# Import (--jsonArray must match how the file was exported)
mongoimport -u root -p --authenticationDatabase admin \
  --db=mydb --collection=users --file=users.json --jsonArray
```

**Read a `.bson` file**

```bash
bsondump file_name.bson                    # print as JSON to screen
bsondump file_name.bson > file_name.json   # convert to a JSON file
```

## 12. Performance tools

```javascript
db.serverStatus()                          // server health and counters
db.currentOp()                             // running operations
db.adminCommand({ getLog: "global" })      // recent log lines
db.users.find({ age: { $gt: 25 } }).explain("executionStats")
```

**Profiler**

```javascript
db.setProfilingLevel(1, { slowms: 100 })   // log only ops slower than 100 ms (recommended)
db.setProfilingLevel(2)                    // logs ALL ops, high overhead
db.system.profile.find().sort({ ts: -1 }).limit(10)
db.setProfilingLevel(0)                    // off
```

**Server parameters**

```javascript
db.adminCommand({ getParameter: 1, internalQueryMaxBlockingSortMemoryUsageBytes: 1 })
db.adminCommand({ setParameter: 1, internalQueryMaxBlockingSortMemoryUsageBytes: 33554432 })
```

> The old name `internalQueryExecMaxBlockingSortBytes` was replaced in 6.0+.
> Check the parameter name for your version before changing it in production.

## 13. Sharding

Only for sharded clusters (run against `mongos`).

```javascript
sh.status()
sh.enableSharding("sales")
sh.shardCollection("sales.orders", { orderId: 1 })
```

## 14. Maintenance

```javascript
db.runCommand({ compact: "users" })        // defragment and release space
```

- Run `compact` on **secondaries first**, then step down the primary and run it
  on the old primary.
- `db.repairDatabase()` was **removed in 4.2**. Use `compact`, or run
  `mongod --repair` with the service stopped as a last resort.

## 15. GridFS usage reports

Collection used below: `ecgc.files`.

**Month-wise files and size (all time)**

```javascript
print("Month    | Files | Size_MB   | Size_GB");
print("---------|-------|-----------|--------");

db.ecgc.files.aggregate([
  { $project: {
      month: { $dateToString: { format: "%Y-%m", date: "$uploadDate" } },
      sizeMB: { $divide: ["$length", 1024 * 1024] },
      sizeGB: { $divide: ["$length", 1024 * 1024 * 1024] }
  } },
  { $group: {
      _id: "$month",
      total_files: { $sum: 1 },
      total_size_MB: { $sum: "$sizeMB" },
      total_size_GB: { $sum: "$sizeGB" }
  } },
  { $sort: { _id: 1 } }
]).forEach(doc => {
  print(
    doc._id.padEnd(8) + " | " +
    doc.total_files.toString().padEnd(5) + " | " +
    doc.total_size_MB.toFixed(2).padEnd(9) + " | " +
    doc.total_size_GB.toFixed(2)
  )
})
```

**Month-wise size, last 6 months**

```javascript
print("Month    | Files | Size_GB");
print("---------|-------|--------");

db.ecgc.files.aggregate([
  { $match: { uploadDate: { $gte: new Date(new Date().setMonth(new Date().getMonth() - 6)) } } },
  { $project: {
      month: { $dateToString: { format: "%Y-%m", date: "$uploadDate" } },
      sizeGB: { $divide: ["$length", 1024 * 1024 * 1024] }
  } },
  { $group: {
      _id: "$month",
      total_files: { $sum: 1 },
      total_size_GB: { $sum: "$sizeGB" }
  } },
  { $sort: { _id: 1 } }
]).forEach(doc => {
  print(
    doc._id.padEnd(8) + " | " +
    doc.total_files.toString().padEnd(5) + " | " +
    doc.total_size_GB.toFixed(2)
  )
})
```

**Year-wise size and file count**

```javascript
db.ecgc.files.aggregate([
  { $project: {
      year: { $year: "$uploadDate" },
      sizeMB: { $divide: ["$length", 1024 * 1024] },
      sizeGB: { $divide: ["$length", 1024 * 1024 * 1024] }
  } },
  { $group: {
      _id: "$year",
      total_size_MB: { $sum: "$sizeMB" },
      total_size_GB: { $sum: "$sizeGB" },
      total_files: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

**Year-wise file count only**

```javascript
db.ecgc.files.aggregate([
  { $project: { year: { $year: "$uploadDate" } } },
  { $group: { _id: "$year", total_files: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```

## 16. Shell helpers

```javascript
it                                         // next batch of a cursor
cls                                        // clear screen
help()                                     // general help
db.help()                                  // database help
db.collection.help()                       // collection help
```
