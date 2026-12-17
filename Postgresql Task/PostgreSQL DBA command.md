# PostgreSQL DBA Cheat Sheet

Day-to-day `psql` and shell commands for monitoring, troubleshooting, replication,
backup and maintenance. Written for PostgreSQL 13 to 17 unless a note says otherwise.

> ⚠️ **Never commit passwords, IPs or real usernames.** Use `~/.pgpass`
> (`chmod 600`) or `PGPASSFILE` instead of putting passwords on the command line.
> Commands marked 🔴 are destructive: test on a non-production system first.

## Table of Contents

1. [psql basics](#1-psql-basics)
2. [Server and config info](#2-server-and-config-info)
3. [Connections](#3-connections)
4. [Active, long-running and blocking queries](#4-active-long-running-and-blocking-queries)
5. [pg_stat_statements](#5-pg_stat_statements)
6. [Sizes, tables and row counts](#6-sizes-tables-and-row-counts)
7. [Vacuum, dead tuples and bloat](#7-vacuum-dead-tuples-and-bloat)
8. [Indexes](#8-indexes)
9. [Functions, triggers and dependencies](#9-functions-triggers-and-dependencies)
10. [Users, roles and privileges](#10-users-roles-and-privileges)
11. [Replication and lag](#11-replication-and-lag)
12. [WAL monitoring](#12-wal-monitoring)
13. [Logical replication / subscriptions](#13-logical-replication--subscriptions)
14. [Backup and restore](#14-backup-and-restore)
15. [pg_rewind](#15-pg_rewind)
16. [OS and Linux helpers](#16-os-and-linux-helpers)
17. [Reference links](#17-reference-links)

---

## 1. psql basics

| Command | Purpose |
|---|---|
| `\l+` | List databases with sizes |
| `\c dbname` | Switch database |
| `\dt+` | List tables |
| `\d table` / `\d+ table` | Describe table |
| `\dn` | List schemas |
| `\du+` | List roles |
| `\df+` | List functions |
| `\dv+` | List views |
| `\dt *.*` | List tables in all schemas |
| `\o file` / `\o` | Send output to a file / stop |
| `\timing` | Toggle query timing |
| `\x` | Toggle expanded output |
| `\e` | Edit the current query in an editor |
| `\g` | Re-run the last query |
| `\s` | Show command history |
| `\password username` | Change a password (prompted, not logged) |
| `\?` / `\h` | Help |
| `\q` | Quit |

```sql
SELECT version();
SELECT current_database(), current_user, current_schema();
SELECT now() AS current_ts;
SELECT oid, datname FROM pg_database WHERE datname = 'database_name';
```

Load a SQL file or restore a dump:

```bash
psql -U postgres -d database_name -f file_name.sql
pg_restore -U postgres -d dvd /path/to/dvdrental.tar
```

Export a query result to CSV from the client:

```sql
\copy (SELECT * FROM actor) TO '/tmp/actor.csv' WITH (FORMAT csv, HEADER)
```

> `COPY ... TO '/path'` writes on the **server** and needs superuser or
> `pg_write_server_files`. Use `\copy` for client-side files.

Quickly create a test table with 20 million rows:

```sql
CREATE TABLE large_test (num1 bigint, num2 double precision, num3 double precision);

INSERT INTO large_test (num1, num2, num3)
SELECT round(random()*10), random(), random()*142
FROM generate_series(1, 20000000) s(i);
```

Copy a table structure, or copy structure and data:

```sql
CREATE TABLE new_table (LIKE actor INCLUDING ALL);
CREATE TABLE new_table_copy AS SELECT * FROM actor;
CREATE TEMP TABLE tmp_copy AS SELECT * FROM actor;   -- session-only temp table
```

## 2. Server and config info

```sql
SELECT inet_server_addr();                                   -- IP of the server you are on
SELECT pg_postmaster_start_time() AS postgres_startup_time;
SELECT now() - pg_postmaster_start_time() AS postgres_uptime;
SELECT current_setting('shared_buffers');                    -- value of one parameter
SHOW data_directory;
```

**Role of this node**

```sql
SELECT pg_is_in_recovery();   -- t = standby (replica), f = primary
```

**Cluster and service info (Debian/Ubuntu)**

```bash
pg_lsclusters                                              # clusters, versions, data dirs
sudo systemctl list-units --type=service --all | grep postgresql
```

**Config files and pending restarts**

```sql
SELECT sourcefile, name, setting FROM pg_file_settings;      -- every setting and its file
SELECT * FROM pg_hba_file_rules;                             -- parsed pg_hba.conf
SELECT pg_reload_conf();                                     -- reload without restart

SELECT name, setting, pending_restart
FROM pg_settings
WHERE pending_restart;                                       -- changed but needs restart

SELECT name, setting, source, sourcefile, sourceline
FROM pg_settings WHERE name = 'wal_keep_size';
```

**Which parameters need reload vs restart**

```sql
SELECT name AS parameter,
       (context IN ('user','superuser','backend','sighup','postmaster')) AS can_be_changed,
       (context = 'postmaster') AS change_requires_restart,
       (context = 'sighup')     AS can_be_changed_by_reload
FROM pg_settings
ORDER BY name;
```

**Key tuning parameters**

```sql
SELECT name, setting, unit
FROM pg_settings
WHERE name IN (
  'max_connections','shared_buffers','effective_cache_size','maintenance_work_mem',
  'checkpoint_completion_target','wal_buffers','default_statistics_target',
  'random_page_cost','effective_io_concurrency','work_mem','huge_pages',
  'min_wal_size','max_wal_size','max_worker_processes',
  'max_parallel_workers_per_gather','max_parallel_workers','max_parallel_maintenance_workers',
  'idle_in_transaction_session_timeout','idle_session_timeout','statement_timeout'
);
```

**Idle session timeouts** (cleaner than killing sessions by hand)

```sql
ALTER SYSTEM SET idle_in_transaction_session_timeout = '15min';
ALTER SYSTEM SET idle_session_timeout = '30min';     -- PostgreSQL 14+
SELECT pg_reload_conf();
```

**Start with a specific config file**

```bash
pg_ctl -D /pg/data/13.6/ -o '--config-file=/path/to/postgresql.conf' start
```

**Timeline ID of the latest checkpoint**

```bash
pg_controldata /path/to/data_directory | grep "Latest checkpoint's TimeLineID"
```

**Build extensions against a specific install**

```bash
export PG_CONFIG=/usr/lib/pgsql-10.2/bin/pg_config
```

## 3. Connections

**Totals versus the limit**

```sql
SELECT
  (SELECT count(*) FROM pg_stat_activity WHERE state = 'idle')   AS idle_connections,
  (SELECT count(*) FROM pg_stat_activity WHERE state = 'active') AS active_connections,
  (SELECT count(*) FROM pg_stat_activity)                        AS total_connections,
  (SELECT setting::int FROM pg_settings WHERE name = 'max_connections') AS max_connections;
```

**Per database: connections and remaining slots**

```sql
SELECT d.datname,
       d.numbackends AS connections,
       current_setting('max_connections')::int AS max_connections,
       current_setting('max_connections')::int - d.numbackends AS remaining_for_this_db_view
FROM pg_stat_database d
WHERE d.datname IS NOT NULL;
```

**By user and state**

```sql
SELECT usename, state, count(*)
FROM pg_stat_activity
GROUP BY usename, state
ORDER BY 3 DESC;
```

**By user and application**

```sql
SELECT usename, application_name, count(*)
FROM pg_stat_activity
GROUP BY usename, application_name
ORDER BY count(*) DESC;
```

**Idle connections by user and client IP**

```sql
SELECT usename, client_addr, count(*) AS connection_count, max(backend_start) AS last_backend_start
FROM pg_stat_activity
WHERE state = 'idle'
GROUP BY usename, client_addr;
```

**Connections per database per day** (based on `backend_start`)

```sql
SELECT date_trunc('day', backend_start) AS connection_date,
       datname AS database_name,
       count(*) AS total_connections
FROM pg_stat_activity
GROUP BY 1, 2
ORDER BY 1 DESC, 3 DESC;
```

**Connection details**

```sql
SELECT usename, application_name, client_addr, client_hostname, client_port, backend_start, state
FROM pg_stat_activity
WHERE state = 'active';
```

**Terminate sessions** 🔴

```sql
-- One session
SELECT pg_terminate_backend(<pid>);

-- Several sessions
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE pid IN (1250948, 1241890, 1244956);

-- Idle for more than 30 minutes (never kills your own session)
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
  AND pid <> pg_backend_pid()
  AND backend_type = 'client backend'
  AND state_change < now() - interval '30 minutes';

-- Everything connected to one database
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'your_database_name'
  AND pid <> pg_backend_pid();
```

> `pg_cancel_backend(pid)` stops only the running query and keeps the session.
> Try it before `pg_terminate_backend`.

## 4. Active, long-running and blocking queries

**Active queries**

```sql
SELECT pid, usename, query, state, query_start
FROM pg_stat_activity
WHERE state = 'active';
```

**Running longer than 5 minutes**

```sql
SELECT pid, usename, query, state, query_start, now() - query_start AS duration
FROM pg_stat_activity
WHERE state = 'active'
  AND now() - query_start > interval '5 minutes'
ORDER BY duration DESC;
```

**Long-running across all databases (hide replication connections)**

```sql
SELECT datname, pid, usename, application_name, client_addr, state,
       query_start, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state <> 'idle'
  AND query NOT LIKE 'START_REPLICATION%'
  AND now() - query_start > interval '1 minute'
ORDER BY duration DESC;
```

**Sessions waiting on I/O**

```sql
SELECT datname, pid, usename, state, wait_event_type, wait_event, query, query_start
FROM pg_stat_activity
WHERE wait_event_type = 'IO'
ORDER BY query_start;
```

**What are active sessions waiting for?**

```sql
SELECT pid, wait_event_type, wait_event, state, left(query, 80) AS query
FROM pg_stat_activity
WHERE state = 'active';
```

**Who is blocking whom (recommended)**

```sql
SELECT a.pid,
       a.usename,
       pg_blocking_pids(a.pid) AS blocked_by,
       a.query AS blocked_query
FROM pg_stat_activity a
WHERE cardinality(pg_blocking_pids(a.pid)) > 0;
```

```sql
SELECT activity.pid,
       activity.usename,
       activity.query,
       blocking.pid   AS blocking_id,
       blocking.query AS blocking_query
FROM pg_stat_activity AS activity
JOIN pg_stat_activity AS blocking
  ON blocking.pid = ANY(pg_blocking_pids(activity.pid));
```

Save the blocking result to CSV (client side):

```sql
\copy (SELECT activity.pid, activity.usename, activity.query, blocking.pid AS blocking_id, blocking.query AS blocking_query FROM pg_stat_activity AS activity JOIN pg_stat_activity AS blocking ON blocking.pid = ANY(pg_blocking_pids(activity.pid))) TO 'blocking.csv' WITH (FORMAT csv, HEADER)
```

**Locks with the owning query**

```sql
SELECT l.pid, a.usename, a.state, l.locktype, l.mode, l.granted,
       l.relation::regclass AS relation,
       a.wait_event_type, a.wait_event, a.query
FROM pg_locks l
JOIN pg_stat_activity a ON a.pid = l.pid
WHERE l.relation IS NOT NULL
ORDER BY l.granted, l.pid;
```

**Lock holder versus waiter**

```sql
SELECT d.datname,
       ha.usename AS hold_user,
       h.pid      AS holder_pid,
       h.mode     AS hold_mode,
       coalesce(c.relname, 'Connect to DB') AS relation,
       substring(ha.query FROM 1 FOR 50) AS hold_sql,
       w.pid      AS waiter_pid,
       w.mode     AS wait_mode,
       CURRENT_TIMESTAMP - wa.query_start AS age,
       substring(wa.query FROM 1 FOR 50) AS wait_sql
FROM pg_locks w
LEFT JOIN pg_class c ON w.relation = c.oid
JOIN pg_locks h ON (w.relation = h.relation
                 OR w.virtualxid = h.virtualxid
                 OR w.transactionid = h.transactionid)
JOIN pg_stat_activity ha ON h.pid = ha.pid
JOIN pg_stat_activity wa ON w.pid = wa.pid
LEFT JOIN pg_database d ON h.database = d.oid
WHERE w.granted = FALSE AND h.granted = TRUE
ORDER BY 7, 10;
```

**Lock types per table**

```sql
SELECT t.relname AS table_name, l.locktype, l.mode, l.granted
FROM pg_locks l
JOIN pg_class t ON l.relation = t.oid
WHERE t.relkind = 'r';
```

**Deadlocks**

Deadlocks are not shown per query. Check the counter, and make sure the log captures them:

```sql
SELECT datname, deadlocks FROM pg_stat_database ORDER BY deadlocks DESC;
SHOW log_lock_waits;      -- should be
