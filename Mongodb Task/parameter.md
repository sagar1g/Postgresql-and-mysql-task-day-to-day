# MongoDB DBA: Important Settings

## Viewing and changing parameters

```javascript
db.adminCommand({ getParameter: "*" })
db.adminCommand({ setParameter: 1, cursorTimeoutMillis: 300000 })
```

Runtime changes are lost on restart unless added to `mongod.conf`.

## Config file (`mongod.conf`)

| Setting | Explanation |
|---|---|
| `storage.dbPath` | Data directory |
| `storage.wiredTiger.engineConfig.cacheSizeGB` | Cache size. Default: larger of 50% of (RAM − 1 GB) or 256 MB |
| `storage.wiredTiger.collectionConfig.blockCompressor` | Compression. Default `snappy`; `zstd` saves more space |
| `storage.directoryPerDB` | Separate folder per database. Set before first storing data |
| `net.port` | Listening port. Default 27017 |
| `net.bindIp` | Addresses to listen on. Default localhost |
| `net.maxIncomingConnections` | Connection limit |
| `net.tls.mode` | `requireTLS` encrypts connections |
| `net.tls.certificateKeyFile` | TLS certificate and key file |
| `security.authorization` | `enabled` enforces role-based access |
| `security.keyFile` | Internal authentication between cluster members (or use x.509) |
| `replication.replSetName` | Replica set name |
| `replication.oplogSizeMB` | Oplog size |
| `sharding.clusterRole` | `shardsvr` or `configsvr` |
| `systemLog.path` | Log file location |
| `systemLog.logAppend` | Append to the log after restart |
| `operationProfiling.mode` | `off`, `slowOp` or `all` |
| `operationProfiling.slowOpThresholdMs` | Slow operation threshold. Default 100 ms |

## Server parameters (`setParameter`)

| Parameter | Explanation |
|---|---|
| `logLevel` | Log detail, 0 to 5. Default 0 |
| `cursorTimeoutMillis` | Idle cursor lifetime. Default 10 minutes |
| `transactionLifetimeLimitSeconds` | Maximum transaction time. Default 60 s |
| `maxIndexBuildMemoryUsageMegabytes` | Index build memory. Default 200 MB |
| `ttlMonitorSleepSecs` | TTL check interval. Default 60 s |
| `notablescan` | Rejects collection scans. Testing only |

## Linux OS settings

- Raise `ulimit` for open files and processes to 64,000
- Set `vm.swappiness` to 1 or 0
- Use XFS for WiredTiger data
- Transparent Huge Pages: enable for MongoDB 8.0+, disable for 7.0 and earlier