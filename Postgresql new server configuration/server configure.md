# PostgreSQL: Recommended Parameter Settings

## Overview

This document lists recommended settings for memory and performance, session timeouts, logging, and autovacuum. Values are examples for a server with about 64 GB RAM and SSD storage. Adjust them to your CPU, RAM, PostgreSQL version, and workload.

| Section | Purpose |
|---|---|
| Memory and performance | Cache, WAL, planner, and parallelism |
| Timeouts | Stop runaway queries, lock waits, and idle sessions |
| Logging | Troubleshooting and auditing |
| Autovacuum | Prevent bloat and transaction ID wraparound |

## 1. Memory and performance parameters

| Parameter | Value | Remark |
|---|---|---|
| `max_connections` | `500` | Maximum concurrent connections. Size it to CPU, RAM, PostgreSQL version, and expected connections. `superuser_reserved_connections` slots are taken from this total, not added to it. Use a pooler such as PgBouncer for high connection counts. Needs restart. |
| `shared_buffers` | `16GB` | Memory used for caching data. Typically 25-40% of RAM. Needs restart. |
| `effective_cache_size` | `48GB` | Planner's estimate of memory available for caching (PostgreSQL plus OS cache). Typically about 75% of RAM. Allocates nothing. |
| `maintenance_work_mem` | `2GB` | Memory for VACUUM, CREATE INDEX, and similar operations. Large enough for maintenance without affecting normal queries. |
| `checkpoint_completion_target` | `0.9` | Spreads checkpoint I/O over this fraction of the checkpoint interval (0.0 to 1.0). Example: interval 5 min x 0.9 = checkpoint spread over 4.5 min. |
| `wal_buffers` | `16MB` | Memory for WAL buffers. 16MB is enough unless write load is very high. |
| `default_statistics_target` | `100` | Amount of statistics collected for the planner. Default is 100. Raise it for complex queries needing better estimates. |
| `random_page_cost` | `1.1` | Cost of a non-sequential page fetch. `1.1` for SSD, `4` for traditional hard drives. Lower values favor index scans. |
| `effective_io_concurrency` | `200` | Number of concurrent disk I/O operations PostgreSQL may issue. 200 is common for modern SSD or NVMe storage. |
| `work_mem` | `8388kB` | Memory per sort or hash operation, per query. One query can use several. Total use is roughly `work_mem x operations x connections`, so avoid large values to prevent swapping. |
| `huge_pages` | `try` | Use huge pages when the OS supports them, otherwise fall back. Worth configuring when `shared_buffers` is large. Needs restart. |
| `min_wal_size` | `2GB` | WAL files are recycled rather than removed while WAL stays below this size. Usually 1-4GB for high-write systems. |
| `max_wal_size` | `8GB` | WAL size that triggers a checkpoint. Typically 3-5 times `min_wal_size`. |
| `max_worker_processes` | `8` | Total background worker processes. Base it on CPU cores. Needs restart. |
| `max_parallel_workers_per_gather` | `4` | Parallel workers per gather node in one query. Higher values help complex queries. |
| `max_parallel_workers` | `8` | Total parallel workers across the server. Must not exceed `max_worker_processes`. |
| `max_parallel_maintenance_workers` | `4` | Parallel workers for maintenance tasks such as CREATE INDEX. |

### Example `postgresql.conf`

```conf
max_connections = 500
shared_buffers = 16GB
effective_cache_size = 48GB
maintenance_work_mem = 2GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 8388kB
huge_pages = try
min_wal_size = 2GB
max_wal_size = 8GB
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4
```

## 2. Timeout parameters

| Parameter | Default | Action on timeout | Main purpose |
|---|---|---|---|
| `statement_timeout` | `0` (disabled) | Cancels the running query | Stop runaway queries |
| `lock_timeout` | `0` (disabled) | Cancels the query waiting for a lock | Avoid long lock waits |
| `idle_in_transaction_session_timeout` | `0` (disabled) | Terminates the session | Prevent open idle transactions (bloat, blocking) |
| `idle_session_timeout` | `0` (disabled) | Terminates the session | Free unused connections (PG 14+) |

Example:

```conf
statement_timeout = 0
lock_timeout = 0
idle_in_transaction_session_timeout = 10min
idle_session_timeout = 0
```

Set them per role or database instead of globally when only some workloads need them:

```sql
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER DATABASE mydb SET idle_in_transaction_session_timeout = '5min';
```

> **Note:** A global `statement_timeout` also applies to maintenance, backups (`pg_dump`), and long reports. Prefer per-role settings.

## 3. Logging parameters

| Parameter | Value | Description | Main purpose |
|---|---|---|---|
| `log_destination` | `'stderr'` | Writes logs to the standard error stream | Defines where logs go |
| `logging_collector` | `on` | Collects log output into log files | Central file-based logging |
| `log_directory` | `'/var/log/edb/as<epas_version>'` | Folder for log files. Replace `<epas_version>` with your EDB Advanced Server version. For community PostgreSQL use `log` or `/var/log/postgresql` | Where logs are stored |
| `log_filename` | `'postgresql-%a.log'`, `'postgresql-%Y-%m-%d.log'`, or `'postgresql-%Y-%m-%d_%H%M%S.log'` | Log file name pattern | Rotation and management |
| `log_truncate_on_rotation` | `on` | Overwrites an existing log file of the same name on rotation instead of appending | Keeps size bounded. Works with `%a` (weekly cycle) |
| `log_rotation_age` | `1d` | Starts a new log file after this time | Daily rotation |
| `log_line_prefix` | `'%t [%p-%l]: user=%u,db=%d,app=%a,client=%h '` | Prefix on every line: timestamp, process ID, line number, user, database, application, client host | Context and traceability |
| `log_lock_waits` | `on` | Logs sessions that wait longer than `deadlock_timeout` for a lock | Diagnose locking problems |
| `log_min_duration_statement` | `900000` (15 min) or `3000` (3 sec) | Logs statements running longer than this many milliseconds | Find long-running queries |
| `log_statement` | `'ddl'` | Logs CREATE, ALTER, DROP statements | Track schema changes |

> **Note on `log_filename`:** `%a` (weekday name) gives 7 files that are reused each week when `log_truncate_on_rotation = on`. The `%Y-%m-%d` patterns create a new file per day that is never overwritten, so manage old files with logrotate or a cleanup job.

Example:

```conf
log_destination = 'stderr'
logging_collector = on
log_directory = '/var/log/edb/as16'
log_filename = 'postgresql-%a.log'
log_truncate_on_rotation = on
log_rotation_age = 1d
log_line_prefix = '%t [%p-%l]: user=%u,db=%d,app=%a,client=%h '
log_lock_waits = on
log_min_duration_statement = 3000
log_statement = 'ddl'
```

Find slow queries:

```bash
grep "duration:" /var/log/edb/as16/postgresql-*.log
```

## 4. Autovacuum parameters

| Parameter | Current setting | Suggested standard setting | Remarks |
|---|---|---|---|
| `autovacuum` | `on` | `on` | Keep enabled to prevent transaction ID wraparound and maintain database health. Requires `track_counts = on`. |
| `autovacuum_analyze_scale_factor` | `0.1` | `0.1` | Fraction of table size before analyze. Appropriate for most workloads. |
| `autovacuum_analyze_threshold` | `50` | `50` | Minimum row changes before analyze. |
| `autovacuum_freeze_max_age` | `200000000` | `200000000` | Maximum transaction ID age before a forced vacuum to prevent wraparound. Needs restart. |
| `autovacuum_max_workers` | `3` | `3` | Number of autovacuum workers. Increase for many busy tables. Needs restart. |
| `autovacuum_multixact_freeze_max_age` | `400000000` | `400000000` | Maximum multixact age before a forced vacuum. Needs restart. |
| `autovacuum_naptime` | `900s` (15 min) | `900s` (15 min) | Time between autovacuum runs per database. PostgreSQL default is `1min`. Lowering it lets autovacuum react faster to bloat. |
| `autovacuum_vacuum_cost_delay` | `2ms` | `10ms` | Pause when the cost limit is reached. Increasing it reduces I/O impact of autovacuum. |
| `autovacuum_vacuum_cost_limit` | `600` | `200` | Work done before pausing. Lower values make autovacuum gentler on I/O. |
| `autovacuum_vacuum_insert_scale_factor` | `0.2` | `0.2` | Fraction of table inserts before an insert-triggered vacuum. Suits insert-heavy workloads. |
| `autovacuum_vacuum_insert_threshold` | `20000` | `20000` | Minimum inserts before an insert-triggered vacuum. `-1` disables. |
| `autovacuum_vacuum_scale_factor` | `0.2` | `0.1` | Fraction of table size before vacuum. Lowering it addresses bloat sooner on large tables. |
| `autovacuum_vacuum_threshold` | `50` | `1000` | Minimum row updates/deletes before vacuum. Raising it avoids frequent vacuums on small tables. |
| `autovacuum_work_mem` | `-1` | `-1` | `-1` uses `maintenance_work_mem`. Adjust to available memory. |

### Example `postgresql.conf` section

```conf
#------------------------------------------------------------------------------
# AUTOVACUUM
#------------------------------------------------------------------------------

autovacuum = on                                 # requires track_counts = on

autovacuum_max_workers = 3                      # change requires restart

autovacuum_naptime = 15min                      # time between autovacuum runs

autovacuum_vacuum_threshold = 50                # min row updates before vacuum

autovacuum_vacuum_insert_threshold = 20000      # min row inserts before vacuum;
                                                # -1 disables insert vacuums

autovacuum_analyze_threshold = 50               # min row updates before analyze

autovacuum_vacuum_scale_factor = 0.1            # fraction of table size before vacuum

autovacuum_vacuum_insert_scale_factor = 0.2     # fraction of inserts over table
                                                # size before insert vacuum

autovacuum_analyze_scale_factor = 0.1           # fraction of table size before analyze

autovacuum_freeze_max_age = 200000000           # max XID age before forced vacuum
                                                # (change requires restart)

autovacuum_multixact_freeze_max_age = 400000000 # max multixact age before forced vacuum
                                                # (change requires restart)

autovacuum_vacuum_cost_delay = 10ms             # -1 means use vacuum_cost_delay

autovacuum_vacuum_cost_limit = 200              # -1 means use vacuum_cost_limit
```

### Per-table override for large or busy tables

```sql
ALTER TABLE public.orders SET (
    autovacuum_vacuum_scale_factor = 0.02,
    autovacuum_analyze_scale_factor = 0.01
);
```

## 5. Apply and verify

Parameters marked "needs restart" (`max_connections`, `shared_buffers`, `huge_pages`, `max_worker_processes`, `autovacuum_max_workers`, `autovacuum_freeze_max_age`, `autovacuum_multixact_freeze_max_age`) require:

```bash
sudo systemctl restart postgresql
```

Everything else can be applied with a reload:

```sql
SELECT pg_reload_conf();
```

Check current values and whether a restart is pending:

```sql
SELECT name, setting, unit, pending_restart
FROM pg_settings
WHERE name IN ('max_connections', 'shared_buffers', 'work_mem', 'autovacuum_naptime');
```

Check that autovacuum is working:

```sql
SELECT relname, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

## To see setting

```sql

SELECT name,
       current_setting(name) AS value,
       source,
       sourcefile,
       pending_restart
FROM pg_settings
WHERE name IN (
  'shared_buffers', 'work_mem', 'maintenance_work_mem', 'effective_cache_size',
  'wal_level', 'max_wal_size', 'checkpoint_completion_target',
  'archive_mode', 'archive_command',
  'autovacuum', 'autovacuum_max_workers', 'log_min_duration_statement',
  'listen_addresses', 'log_connections', 'log_disconnections', 'log_hostname',
  'logging_collector', 'log_statement', 'log_directory', 'log_filename',
  'log_rotation_age', 'shared_preload_libraries'
)
OR name LIKE 'pgaudit.%'
ORDER BY name;

```


## Notes

- These are starting points. Test changes and monitor before applying them to production.
- Keep `shared_buffers`, `work_mem x connections`, and OS needs within physical RAM to avoid swapping.
- `max_parallel_workers` should not exceed `max_worker_processes`, and `max_parallel_workers_per_gather` should not exceed `max_parallel_workers`.
- Keep `autovacuum` on. Turning it off risks table bloat and transaction ID wraparound.

## References

- PostgreSQL resource settings: https://www.postgresql.org/docs/current/runtime-config-resource.html
- PostgreSQL logging settings: https://www.postgresql.org/docs/current/runtime-config-logging.html
- PostgreSQL autovacuum settings: https://www.postgresql.org/docs/current/runtime-config-autovacuum.html
