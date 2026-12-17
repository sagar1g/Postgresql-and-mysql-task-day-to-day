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
SHOW log_lock_waits;      -- should be on
SHOW deadlock_timeout;    -- default 1s
```

**Temp file usage**

Which sessions are writing temp files right now:

```sql
WITH tablespaces AS (
    SELECT spcname AS tbl_name,
           coalesce(nullif(pg_tablespace_location(oid), ''),
                    (current_setting('data_directory') || '/base')) AS tbl_location
    FROM pg_tablespace
),
tablespace_suffix AS (
    SELECT tbl_name, tbl_location || '/pgsql_tmp' AS path
    FROM tablespaces
    WHERE tbl_name = 'pg_default'
    UNION ALL
    SELECT tbl_name, tbl_location || '/' || path || '/pgsql_tmp'
    FROM tablespaces, LATERAL pg_ls_dir(tbl_location) AS path
    WHERE path ~ ('PG_' || substring(current_setting('server_version') FROM '^(?:\d\.\d\d?|\d+)'))
),
stat AS (
    SELECT substring(file from '\d+\d') AS pid,
           tbl_name AS temp_tablespace,
           pg_size_pretty(sum(pg_size_bytes(size))) AS size
    FROM tablespace_suffix,
         LATERAL pg_ls_dir(path, true, false) AS file,
         LATERAL pg_size_pretty((pg_stat_file(path || '/' || file, true)).size) AS size
    GROUP BY pid, temp_tablespace
)
SELECT a.datname, a.pid,
       coalesce(size, '0 MB') AS temp_size_written,
       coalesce(temp_tablespace, 'not using temp files') AS temp_tablespace,
       a.application_name, a.client_addr, a.usename,
       (clock_timestamp() - a.query_start)::interval(0) AS duration,
       trim(trailing ';' FROM left(query, 1000)) AS query,
       a.state,
       a.wait_event_type || ':' || a.wait_event AS wait
FROM pg_stat_activity AS a
LEFT JOIN stat ON a.pid = stat.pid::int
WHERE a.pid != pg_backend_pid()
ORDER BY temp_size_written DESC;
```

Cumulative temp usage per database since the last stats reset:

```sql
SELECT datname, temp_files, pg_size_pretty(temp_bytes) AS temp_size
FROM pg_stat_database
ORDER BY temp_bytes DESC;
```

## 5. pg_stat_statements

Requires `shared_preload_libraries = 'pg_stat_statements'` and
`CREATE EXTENSION pg_stat_statements;`. Column names below are for PostgreSQL 13+.

**Top 10 queries by share of total execution time**

```sql
WITH total AS (
    SELECT sum(total_exec_time) AS all_time FROM pg_stat_statements
)
SELECT query,
       calls,
       round(total_exec_time::numeric, 2) AS total_exec_ms,
       round(mean_exec_time::numeric, 2)  AS mean_exec_ms,
       round(stddev_exec_time::numeric, 2) AS stddev_ms,
       rows,
       round((total_exec_time / total.all_time * 100)::numeric, 2) AS pct_of_total_time
FROM pg_stat_statements, total
ORDER BY total_exec_time DESC
LIMIT 10;
```

> This is a share of **query execution time**, not OS CPU usage.

Function statistics (needs `track_functions = 'pl'` or `'all'`):

```sql
SELECT funcid, schemaname, funcname, calls, total_time, self_time
FROM pg_stat_user_functions
ORDER BY total_time DESC;
```

## 6. Sizes, tables and row counts

**Database sizes**

```sql
SELECT datname AS database,
       pg_size_pretty(pg_database_size(datname)) AS size,
       round(pg_database_size(datname) / (1024^3), 2) AS size_gb
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

**Table size** (table + indexes + TOAST)

```sql
SELECT pg_size_pretty(pg_total_relation_size('public."Collections"')) AS table_size;
```

**Biggest 10 tables**

```sql
SELECT n.nspname AS schema_name,
       c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 10;
```

**Size breakdown per table** (table heap, indexes, and the rest, which is mainly TOAST)

```sql
SELECT n.nspname AS schema_name,
       c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap_size,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes_size,
       pg_size_pretty(pg_total_relation_size(c.oid) - pg_relation_size(c.oid) - pg_indexes_size(c.oid)) AS toast_and_other
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 20;
```

> The leftover value is TOAST, **not** fragmentation. For real bloat see
> [section 7](#7-vacuum-dead-tuples-and-bloat).

**Table count per schema**

```sql
SELECT table_schema, count(*) AS table_count
FROM information_schema.tables
WHERE table_type = 'BASE TABLE'
GROUP BY table_schema
ORDER BY table_count DESC;
```

`table_type` values: `BASE TABLE`, `VIEW`, `FOREIGN`, `LOCAL TEMPORARY`.

**Estimated row counts** (fast; from statistics)

```sql
SELECT schemaname, relname AS table_name, n_live_tup AS estimated_rows
FROM pg_stat_user_tables
ORDER BY n_live_tup DESC;
```

> `n_live_tup` is an estimate. Use `SELECT count(*)` when you need the exact number.

**Tables, columns and types in all user schemas**

```sql
SELECT table_schema, table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema NOT IN ('information_schema', 'pg_catalog')
ORDER BY table_schema, table_name, ordinal_position;
```

**Find a table by OID, or the OID of a table**

```sql
SELECT oid FROM pg_class WHERE relname = 't_bppdata_3p';
SELECT oid, relname, relnamespace FROM pg_class WHERE oid = 231109;
SELECT * FROM pg_attribute  WHERE attrelid = 231109;
SELECT * FROM pg_constraint WHERE conrelid = 231109;
```

**Dependencies**

```sql
SELECT dep.deptype,
       rel.relname     AS dependent_object,
       ref_rel.relname AS referenced_table
FROM pg_depend dep
JOIN pg_class rel     ON dep.objid    = rel.oid
JOIN pg_class ref_rel ON dep.refobjid = ref_rel.oid
WHERE ref_rel.relname = 'table_name';
```

**Drop a database even with active connections** 🔴 (PostgreSQL 13+)

```sql
DROP DATABASE database_name WITH (FORCE);
```

## 7. Vacuum, dead tuples and bloat

**Tables with the most dead tuples**

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_pct,
       last_vacuum, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup >= 1000
ORDER BY n_dead_tup DESC
LIMIT 10;
```

**One table**

```sql
SELECT relname, n_dead_tup FROM pg_stat_user_tables WHERE relname = 'max_mtr_view';
```

**Generate VACUUM commands for tables with dead tuples**

```sql
SELECT format('VACUUM (ANALYZE) %I.%I;', schemaname, relname)
FROM pg_stat_user_tables
WHERE schemaname = 'dwh'
  AND n_dead_tup > 0
ORDER BY n_dead_tup DESC;
```

**Last analyze / vacuum times**

```sql
SELECT relname, last_analyze, last_autoanalyze, last_vacuum, last_autovacuum
FROM pg_stat_all_tables
WHERE relname = 'collections';
```

Refresh planner statistics:

```sql
ANALYZE schema_name.table_name;
```

**Schema-level dead-tuple ratio and last vacuum**

```sql
SELECT schemaname,
       sum(n_live_tup) AS live_tuples,
       sum(n_dead_tup) AS dead_tuples,
       round(100.0 * sum(n_dead_tup) / nullif(sum(n_live_tup) + sum(n_dead_tup), 0), 2) AS dead_pct,
       max(last_vacuum)     AS last_manual_vacuum,
       max(last_autovacuum) AS last_auto_vacuum
FROM pg_stat_user_tables
WHERE schemaname IN ('cdb', 'dwh', 'fep')
GROUP BY schemaname
ORDER BY dead_pct DESC;
```

> For exact bloat numbers use the `pgstattuple` extension:
> `SELECT * FROM pgstattuple('schema.table');`

**Buffer cache hit ratio per database** (aim for 0.99 or higher on OLTP)

```sql
SELECT datname,
       round(blks_hit::numeric / nullif(blks_hit + blks_read, 0), 4) AS buffer_hit_ratio
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY datname;
```

## 8. Indexes

**Indexes on a table, with usage**

```sql
SELECT schemaname, relname AS tablename, indexrelname AS indexname, idx_scan
FROM pg_stat_all_indexes
WHERE relname = 'your_table_name';
```

**Index definitions**

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'your_table_name';
```

**Index columns**

```sql
SELECT i.relname AS index_name,
       array_agg(a.attname ORDER BY a.attnum) AS index_columns
FROM pg_class t
JOIN pg_index ix     ON t.oid = ix.indrelid
JOIN pg_class i      ON i.oid = ix.indexrelid
JOIN pg_attribute a  ON a.attrelid = t.oid AND a.attnum = ANY(ix.indkey)
WHERE t.relname = 'your_table_name'
GROUP BY i.relname;
```

**Does an index exist?**

```sql
SELECT * FROM pg_indexes
WHERE indexname = 'your_index_name' AND schemaname = 'your_schema_name';
```

**Index sizes**

```sql
SELECT indexrelname AS index_name,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE schemaname = 'public'          -- change schema as needed
ORDER BY pg_relation_size(indexrelid) DESC;
```

**Unused indexes** (check `idx_scan = 0` over a long period before dropping)

```sql
SELECT schemaname, relname, indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

**Generate REINDEX commands** (schema-qualified)

```sql
-- One table
SELECT format('REINDEX INDEX CONCURRENTLY %I.%I;', schemaname, indexname)
FROM pg_indexes
WHERE schemaname = 'plf' AND tablename = 'table_name';

-- Whole schema
SELECT format('REINDEX INDEX CONCURRENTLY %I.%I;', schemaname, indexname)
FROM pg_indexes
WHERE schemaname = 'plf';
```

> `CONCURRENTLY` (PostgreSQL 12+) avoids blocking writes but cannot run inside a
> transaction block. Run the generated statements one at a time.

## 9. Functions, triggers and dependencies

**Does a function exist, and where?**

```sql
SELECT p.proname, n.nspname
FROM pg_proc p
JOIN pg_namespace n ON p.pronamespace = n.oid
WHERE p.proname = 'rectification1';
```

**Function signature and return type**

```sql
SELECT proname,
       pg_get_function_arguments(oid) AS arguments,
       pg_get_function_result(oid)    AS return_type
FROM pg_proc
WHERE proname = 'function_name';
```

**All user functions**

```sql
SELECT n.nspname AS schema_name,
       p.proname AS function_name,
       pg_get_function_arguments(p.oid) AS arguments,
       pg_get_function_result(p.oid)    AS return_type,
       pg_get_userbyid(p.proowner)      AS owner
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.prokind = 'f'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
  AND n.nspname NOT LIKE 'pg_%'
ORDER BY schema_name, function_name;
```

**All user procedures**

```sql
SELECT n.nspname AS schema_name,
       p.proname AS procedure_name,
       pg_get_function_arguments(p.oid) AS arguments
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.prokind = 'p'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
  AND n.nspname NOT LIKE 'pg_%'
ORDER BY schema_name, procedure_name;
```

**Change function owner** (generates the statements; review before running)

```sql
SELECT format('ALTER FUNCTION %s OWNER TO %I;', p.oid::regprocedure, 'new_owner')
FROM pg_proc p
JOIN pg_namespace n ON p.pronamespace = n.oid
WHERE n.nspname = 'public'
  AND p.prokind = 'f'
  AND pg_get_userbyid(p.proowner) = 'old_owner'
ORDER BY p.proname;
```

> `oid::regprocedure` includes argument types, so overloaded functions work.

**Which tables use a trigger function**

```sql
SELECT tgrelid::regclass AS table_name, tgname AS trigger_name
FROM pg_trigger
WHERE tgfoid = 'issue_endorse.ecgc_pol_schedule_fun'::regproc
  AND NOT tgisinternal;
```

**Triggers on one table**

```sql
SELECT t.tgname AS trigger_name,
       t.tgrelid::regclass AS table_name,
       p.proname AS function_name,
       n.nspname AS schema_name,
       t.tgenabled
FROM pg_trigger t
JOIN pg_class c     ON t.tgrelid = c.oid
JOIN pg_namespace n ON c.relnamespace = n.oid
JOIN pg_proc p      ON t.tgfoid = p.oid
WHERE c.relname = 'ecgc_pol_schedule'
  AND n.nspname = 'issue_endorse'
  AND NOT t.tgisinternal;
```

**Disable and enable triggers** 🔴

Do **not** update `pg_trigger` directly (`UPDATE pg_trigger SET tgenabled = 'D'`). It bypasses
locking and cache invalidation and can corrupt behaviour. Use supported commands:

```sql
-- One trigger
ALTER TABLE schema.table DISABLE TRIGGER trigger_name;
ALTER TABLE schema.table ENABLE  TRIGGER trigger_name;

-- All user triggers on one table
ALTER TABLE schema.table DISABLE TRIGGER USER;
ALTER TABLE schema.table ENABLE  TRIGGER USER;

-- For the current session only (superuser): skips normal triggers and FK checks
SET session_replication_role = replica;
SET session_replication_role = DEFAULT;
```

Generate the statements for every table that has user triggers:

```sql
SELECT DISTINCT format('ALTER TABLE %s DISABLE TRIGGER USER;', tgrelid::regclass)
FROM pg_trigger
WHERE NOT tgisinternal AND tgenabled = 'O';
```

## 10. Users, roles and privileges

**Role attributes**

```sql
SELECT rolname AS user_name,
       oid AS user_id,
       rolsuper AS is_superuser,
       rolinherit AS can_inherit,
       rolcreaterole AS can_create_role,
       rolcreatedb AS can_create_db,
       rolcanlogin AS can_login,
       rolreplication AS can_replicate,
       rolbypassrls AS bypass_rls,
       rolvaliduntil AS account_expiry
FROM pg_roles
ORDER BY rolname;
```

**Login users with expiry, memberships and schema access**

```sql
SELECT r.rolname AS usename,
       CASE WHEN r.rolvaliduntil = 'infinity' THEN 'infinity'
            ELSE to_char(r.rolvaliduntil AT TIME ZONE 'UTC', 'YYYY-MM-DD HH24:MI:SSOF')
       END AS "Expiry (UTC)",
       ARRAY(SELECT m2.rolname
             FROM pg_auth_members am
             JOIN pg_roles m2 ON am.roleid = m2.oid
             WHERE am.member = r.oid) AS member_of,
       r.rolsuper, r.rolcreaterole, r.rolcreatedb,
       coalesce(string_agg(n.nspname, ',' ORDER BY n.nspname), '') AS schema_access
FROM pg_roles r
LEFT JOIN pg_namespace n
       ON has_schema_privilege(r.rolname, n.nspname, 'USAGE')
      AND n.nspname NOT IN ('pg_catalog', 'information_schema')
      AND n.nspname NOT LIKE 'pg_temp_%'
      AND n.nspname NOT LIKE 'pg_toast%'
WHERE r.rolcanlogin
GROUP BY r.rolname, r.rolsuper, r.rolcreaterole, r.rolcreatedb, r.rolvaliduntil, r.oid
ORDER BY r.rolname;
```

**Privileges of one user**

```sql
SELECT grantee, table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'username';
```

**SELECT / INSERT / UPDATE / DELETE per table for a user**

```sql
SELECT table_schema, table_name,
       bool_or(privilege_type = 'SELECT') AS can_select,
       bool_or(privilege_type = 'INSERT') AS can_insert,
       bool_or(privilege_type = 'UPDATE') AS can_update,
       bool_or(privilege_type = 'DELETE') AS can_delete
FROM information_schema.role_table_grants
WHERE grantee = 'username'
GROUP BY table_schema, table_name
ORDER BY table_schema, table_name;
```

**Who has access to a view or table**

```sql
SELECT grantee, privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'view_name' AND table_schema = 'schema_name';
```

**All user privileges outside system schemas**

```sql
SELECT grantee AS user_name, table_catalog, table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY grantee, table_name;
```

> `information_schema.role_table_grants` only shows grants where the current user is
> the grantor or grantee, plus roles they belong to. Run it as a superuser for the full picture.

## 11. Replication and lag

**On the standby**

```sql
SELECT pg_is_in_recovery(),
       pg_is_wal_replay_paused(),
       pg_last_wal_receive_lsn(),
       pg_last_wal_replay_lsn(),
       pg_last_xact_replay_timestamp();
```

**Lag as time**

```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;

-- In minutes
SELECT extract(epoch FROM now() - pg_last_xact_replay_timestamp()) / 60 AS replication_lag_minutes;

-- Safe on both primary and standby
SELECT CASE WHEN pg_is_in_recovery()
            THEN now() - pg_last_xact_replay_timestamp()
       END AS replication_lag;
```

> On an idle primary, time-based lag keeps growing because no new transactions are
> replayed. Use the byte-based lag below to confirm.

**Full standby check**

```sql
SELECT pg_is_in_recovery() AS is_standby,
       pg_last_wal_receive_lsn() AS receive,
       pg_last_wal_replay_lsn()  AS replay,
       pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn() AS synced,
       extract(epoch FROM now() - pg_last_xact_replay_timestamp())::int AS lag_seconds;
```

**Watch it live**

```bash
watch -n 5 "psql -U postgres -d postgres -c \"SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;\""
```

```sql
-- inside psql: repeat every second
SELECT pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn()  AS replayed,
       now() - pg_last_xact_replay_timestamp() AS delay,
       CASE WHEN pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn() THEN 'In sync' ELSE 'Lagging' END AS status
\watch 1
```

**On the primary: lag in bytes (PostgreSQL 10+)**

```sql
SELECT pid, usename, application_name, client_addr, state, sync_state,
       pg_current_wal_lsn() AS current_lsn,
       replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn)   AS sent_lag_bytes,
       pg_wal_lsn_diff(sent_lsn, write_lsn)              AS write_lag_bytes,
       pg_wal_lsn_diff(write_lsn, flush_lsn)             AS flush_lag_bytes,
       pg_wal_lsn_diff(flush_lsn, replay_lsn)            AS replay_lag_bytes,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS total_lag_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

**Before PostgreSQL 10** (old function and column names)

```sql
SELECT pid, application_name, client_addr, state,
       pg_current_xlog_location() AS current_lsn,
       replay_location,
       pg_xlog_location_diff(pg_current_xlog_location(), replay_location) AS replication_lag_bytes
FROM pg_stat_replication;      -- run on the primary
```

**Pause and resume replay on a standby**

```sql
SELECT pg_wal_replay_pause();     -- stop applying WAL (still receives it)
SELECT pg_wal_replay_resume();    -- continue applying WAL
```

**Convert a streaming replica to logical replication (PG 17)**

See [pg_createsubscriber](#17-reference-links).

## 12. WAL monitoring

**WAL file count in `pg_wal`**

```sql
SELECT count(*) AS wal_file_count
FROM pg_ls_waldir()
WHERE name ~ '^[0-9A-F]{24}$';
```

**WAL files and size per hour**

```sql
SELECT date_trunc('hour', modification) AS hour,
       count(*) AS no_of_wal,
       trunc(sum(size) / (1024.0 * 1024 * 1024), 2) AS size_in_gb
FROM pg_ls_waldir()
GROUP BY 1
ORDER BY 1;
```

**WAL files and size per day**

```sql
SELECT to_char(modification, 'YYYY-MM-DD') AS wal_date,
       count(*) AS wal_count,
       pg_size_pretty(sum(size)) AS total_wal_size
FROM pg_ls_waldir()
GROUP BY 1
ORDER BY 1 DESC;
```

> `pg_ls_waldir()` only shows what is **currently** in `pg_wal`. For long-term
> history, check `pg_stat_archiver` or your archive location.

**WAL activity counters** (PostgreSQL 14+)

```sql
SELECT now() AS capture_time, wal_records, wal_fpi, wal_bytes, wal_buffers_full,
       wal_write, wal_sync, stats_reset
FROM pg_stat_wal;
-- wal_write_time and wal_sync_time exist in 14 to 17; they need track_wal_io_timing = on
```

**How much WAL was generated between two LSNs**

```sql
SELECT pg_size_pretty(pg_wal_lsn_diff('28/F0F29A10', '27/98837250')) AS wal_generated;
SELECT round(pg_wal_lsn_diff('162F/A1BDADA0', '162F/670509C8') / pow(1024, 3.0), 2) AS gib;
```

**LSN to WAL file name**

```sql
SELECT pg_walfile_name('261E/8981B5C8');
```

**Archiver status**

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

**Clean archived WAL** 🔴 (only files older than the given WAL name are removed)

```bash
# Dry run first (-n lists what would be removed)
/usr/lib/postgresql/14/bin/pg_archivecleanup -n /archival 00000001000022EF00000055

# Real run (-d prints each removal)
/usr/lib/postgresql/14/bin/pg_archivecleanup -d /archival 00000001000022EF00000055
```

> Pick the WAL name from the standby's last checkpoint (`pg_controldata`), never from
> the primary, or you may delete WAL the standby still needs.

**Last resort for corrupt WAL** 🔴

```bash
/usr/lib/postgresql/14/bin/pg_resetwal -f /var/lib/postgresql/14/main
```

> `pg_resetwal` can lose committed data and leave the cluster inconsistent. Use it only
> when there is no backup, then dump and restore into a fresh cluster.

## 13. Logical replication / subscriptions

**Drop a subscription cleanly**

```sql
ALTER SUBSCRIPTION test_sub DISABLE;
ALTER SUBSCRIPTION test_sub SET (slot_name = NONE);
DROP SUBSCRIPTION test_sub;
```

Setting `slot_name = NONE` detaches the remote slot. Drop the slot on the publisher
afterwards if it still exists:

```sql
SELECT pg_drop_replication_slot('test_sub');
```

**Replication slots (a stuck slot can fill the disk with WAL)**

```sql
SELECT slot_name, slot_type, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
FROM pg_replication_slots;
```

## 14. Backup and restore

### pg_basebackup

Build a standby from a primary:

```bash
pg_basebackup -h <primary_host> -U <replication_user> -D /var/lib/pgsql/15/data \
  -Xs -R -P --checkpoint=fast > backup.log 2>&1
```

| Option | Meaning |
|---|---|
| `-D` | Target data directory (must be empty) |
| `-h` / `-p` / `-U` | Source host, port, user |
| `-Xs` | Stream WAL during the backup so the copy is self-consistent |
| `-R` | Create `standby.signal` and `primary_conninfo` (standby setup) |
| `-P` | Show progress |
| `--checkpoint=fast` | Do not wait for the next scheduled checkpoint |
| `--max-rate=10M` | Throttle the transfer |
| `-Ft` | Tar format: `base.tar` and `pg_wal.tar` |
| `-Z 1` | Gzip compression, level 1 (fastest) |
| `-l "label"` | Backup label |

Compressed tar backup with a timestamped folder:

```bash
backup_dir=/backup
/usr/lib/pgsql-15.3/bin/pg_basebackup -U postgres -p 5432 \
  -D "$backup_dir/PostgreSQL_Base_Backup_$(date +%d-%m-%y-%H%M%S)" \
  -l "$(date)" -Ft -R -Z 1 -P >> "$backup_dir/Status.log" 2>&1
```

> `-R` is for building a replica. For a point-in-time restore, remove `standby.signal`
> and set `recovery_target_*` instead.

**If the backup seems stuck at "waiting for checkpoint"**

Force an immediate checkpoint on the primary, or use `--checkpoint=fast`:

```sql
CHECKPOINT;
```

**Monitor progress**

```sql
SELECT * FROM pg_stat_progress_basebackup;
```

### pg_dump and pg_restore

```bash
# Plain SQL, compressed
pg_dump -U username -h hostname -d database_name | gzip > backup_name.sql.gz

# Custom format (single file, selective restore)
pg_dump -U username -h hostname -d database_name -Fc -f backup_name.dump

# Directory format with parallel jobs (-j only works with -Fd)
pg_dump -U postgres -h localhost -d mydatabase -Fd -j 4 -Z 6 -f mydatabase_backup_dir

# One schema, without privileges and ownership
pg_dump -U <user> -h <host> -p 5432 -Fc -d <database> --schema <schema> -v -x -O \
  -f /backup/schema_backup.dump
```

| Option | Meaning |
|---|---|
| `-Fc` | Custom format |
| `-Fd` | Directory format (supports `-j`) |
| `-j N` | Parallel jobs |
| `-Z N` | Compression level (9 is slow; 4 to 6 is usually enough) |
| `-v` | Verbose |
| `-x` | Skip privileges (GRANT/REVOKE) |
| `-O` | Skip ownership |

**Restore**

```bash
pg_restore -U postgres -d QA -j 8 -v backup_dir_or_file > restore.log 2>&1 &
```

**Windows: one table, data only**

```bat
"C:\Program Files\PostgreSQL\15\pgAdmin 4\runtime\pg_dump.exe" ^
  --file "D:\backup_query\table.backup" --host "<host>" --port "5432" --username "<user>" ^
  --no-password --verbose --format=c --blobs --data-only --no-owner --no-privileges ^
  --table "schema.table" "database_name"

"C:\Program Files\PostgreSQL\15\pgAdmin 4\runtime\pg_restore.exe" ^
  --host "<host>" --port "5432" --username "<user>" --no-password ^
  --dbname "database_name" --data-only --verbose --schema "schema" --table "table" ^
  "D:\backup\table.backup"
```

**Cloud copy (GCP)**

```bash
gcloud storage cp gs://<bucket>/<path>/all_dbs.sql /backup
```

## 15. pg_rewind

Re-sync an old primary so it can follow the new one. Requires `wal_log_hints = on` or
data checksums, and the target cluster must be **cleanly shut down**.

```bash
# Put the password in ~/.pgpass or PGPASSFILE, never in the command
/usr/lib/pgsql-15.3/bin/pg_rewind \
  --target-pgdata=/application/postgresql-15/data \
  --source-server="host=<new_primary_host> user=postgres dbname=postgres" \
  -P > rewind.log 2>&1
```

## 16. OS and Linux helpers

**sar**

```bash
sar -u 5 10          # CPU every 5 s, 10 samples
sar -r 5 10          # memory
sar -d 5 10          # disk I/O
sar -q 5 10          # load average
sar -u -f /var/log/sa/sa$(date +%d -d today) -s 08:00:01 -e 08:30:00   # history window
```

| Symptom | What to check |
|---|---|
| High CPU | `EXPLAIN (ANALYZE, BUFFERS)` on top queries, missing indexes |
| High memory | `work_mem`, `shared_buffers`, `temp_buffers`, `maintenance_work_mem` |
| Slow disk I/O | Checkpoint settings (`checkpoint_timeout`, `max_wal_size`), faster storage |
| Too many connections | Connection pooling (PgBouncer), idle timeouts |

**File listing tricks**

```bash
# Files modified on Nov 10 between 15:01 and 15:02, counted
ls -l | awk '$6 == "Nov" && $7 == "10" && $8 >= "15:01" && $8 < "15:02"' | wc -l

# Total size of files modified on Mar 5
ls -lrth | grep "Mar  5" | awk '{print $9}' | xargs du -sch
```

## 17. Reference links

- Convert a streaming replica to logical replication with `pg_createsubscriber` (PG 17):
  https://www.mydbops.com/blog/postgresql-17-convert-streaming-replica-to-logical-replication-with-pg-createsubscriber
- PostgreSQL 18 yum repo (RHEL 9, x86_64):
  https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/
- Checkpoint process explained:
  https://medium.com/@wasiualhasib/checkpoint-process-in-postgresql-c5f362a5e296
