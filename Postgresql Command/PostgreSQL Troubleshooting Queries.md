# PostgreSQL Troubleshooting Queries

Two quick references for production DBAs:

1. [20 everyday troubleshooting queries](#part-1-20-everyday-troubleshooting-queries)
2. [10 dangerous problems and how to detect them early](#part-2-10-dangerous-problems-and-early-detection)

> Tested for PostgreSQL 13 and newer. `pg_ls_waldir()` and `pg_stat_progress_vacuum`
> need a superuser or the `pg_monitor` role. 🔴 marks commands that change the system.

---

## Part 1: 20 everyday troubleshooting queries

### Sessions and connections

**1. Active queries**

```sql
SELECT pid, usename, datname, state, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE state <> 'idle'
  AND pid <> pg_backend_pid();
```

**2. Long-running queries**

```sql
SELECT pid,
       usename,
       now() - query_start AS duration,
       state,
       query
FROM pg_stat_activity
WHERE state <> 'idle'
  AND query_start IS NOT NULL
  AND pid <> pg_backend_pid()
ORDER BY duration DESC;
```

**3. Cancel or kill a query** 🔴

```sql
-- Gentle: stops the running query, keeps the session
SELECT pg_cancel_backend(<PID>);

-- Forceful: closes the whole session
SELECT pg_terminate_backend(<PID>);
```

**4. Total connections**

```sql
SELECT count(*) AS total_connections FROM pg_stat_activity;
```

**5. Max connections and how full it is**

```sql
SHOW max_connections;

SELECT count(*) AS used,
       current_setting('max_connections')::int AS max,
       round(100.0 * count(*) / current_setting('max_connections')::int, 1) AS pct_used
FROM pg_stat_activity;
```

### Sizes

**6. Database size**

```sql
SELECT datname,
       pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

**7. Top 10 largest tables** (table + indexes + TOAST)

```sql
SELECT schemaname,
       relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;
```

### Vacuum and bloat

**8. Dead tuples**

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;
```

**9. Last autovacuum** (tables never vacuumed appear first)

```sql
SELECT schemaname, relname, last_autovacuum, last_vacuum
FROM pg_stat_user_tables
ORDER BY last_autovacuum ASC NULLS FIRST;
```

**10. Autovacuum count**

```sql
SELECT schemaname, relname, autovacuum_count, autoanalyze_count
FROM pg_stat_user_tables
ORDER BY autovacuum_count DESC;
```

**11. Running vacuum**

```sql
SELECT pid,
       relid::regclass AS table_name,
       phase,
       heap_blks_scanned,
       heap_blks_total
FROM pg_stat_progress_vacuum;
```

**12. Table bloat indicator** (dead tuple percentage)

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_pct
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY dead_pct DESC NULLS LAST;
```

> This is an estimate. For exact bloat use the `pgstattuple` extension:
> `SELECT * FROM pgstattuple('schema.table');`

### Indexes

**13. Index usage vs sequential scans**

```sql
SELECT schemaname, relname, seq_scan, idx_scan,
       round(100.0 * idx_scan / nullif(seq_scan + idx_scan, 0), 1) AS idx_scan_pct
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

A large table with many `seq_scan` and few `idx_scan` is a candidate for a new index.

**14. Unused indexes**

```sql
SELECT s.schemaname, s.relname, s.indexrelname, s.idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique        -- keep unique and primary key indexes
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

> `idx_scan` resets with `pg_stat_reset()` and on crash recovery. Check that stats are old
> enough before dropping anything.

### Locks

**15. Current locks (with the owning query)**

```sql
SELECT l.pid, a.usename, l.locktype, l.mode, l.granted,
       l.relation::regclass AS relation, a.query
FROM pg_locks l
JOIN pg_stat_activity a ON a.pid = l.pid
WHERE l.pid <> pg_backend_pid()
ORDER BY l.granted, l.pid;
```

**16. Blocking queries**

```sql
SELECT blocked.pid   AS blocked_pid,
       blocked.usename AS blocked_user,
       blocked.query AS blocked_query,
       blocking.pid  AS blocking_pid,
       blocking.usename AS blocking_user,
       blocking.state AS blocking_state,
       blocking.query AS blocking_query,
       now() - blocked.query_start AS blocked_for
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY (pg_blocking_pids(blocked.pid))
ORDER BY blocked_for DESC;
```

### Replication and WAL

**17. Replication status** (run on the primary)

```sql
SELECT application_name, client_addr, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

**18. WAL directory size**

```sql
SELECT count(*) AS wal_files,
       pg_size_pretty(sum(size)) AS wal_size
FROM pg_ls_waldir();
```

### Statistics and transactions

**19. Last analyze**

```sql
SELECT schemaname, relname, last_analyze, last_autoanalyze, n_mod_since_analyze
FROM pg_stat_user_tables
ORDER BY greatest(last_analyze, last_autoanalyze) ASC NULLS FIRST;
```

**20. Oldest transactions**

```sql
SELECT pid,
       usename,
       state,
       now() - xact_start AS xact_age,
       age(backend_xmin) AS xmin_age,
       query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
   OR xact_start IS NOT NULL
ORDER BY age(backend_xmin) DESC NULLS LAST;
```

---

## Part 2: 10 dangerous problems and early detection

### 1. Transaction ID wraparound (critical)

If old rows are never frozen, PostgreSQL eventually **stops accepting writes** to protect data.
The hard limit is about 2.1 billion. Autovacuum starts forced "anti-wraparound" vacuums at
`autovacuum_freeze_max_age` (default 200 million).

```sql
-- Per database
SELECT datname,
       age(datfrozenxid) AS xid_age,
       round(100.0 * age(datfrozenxid) / 2147483647, 1) AS pct_to_wraparound
FROM pg_database
ORDER BY xid_age DESC;

-- Per table (find the one holding it back)
SELECT c.oid::regclass AS table_name,
       age(c.relfrozenxid) AS xid_age
FROM pg_class c
WHERE c.relkind IN ('r', 'm', 't')
ORDER BY age(c.relfrozenxid) DESC
LIMIT 10;
```

⚠️ **Alert at 1 billion, act at 1.5 billion.** Do not wait for 2 billion.
Fix: run `VACUUM (FREEZE, VERBOSE) table_name;`, and remove blockers (old transactions,
stuck replication slots, orphaned prepared transactions).

### 2. Autovacuum not running

```sql
SHOW autovacuum;

SELECT schemaname, relname, last_autovacuum, n_dead_tup
FROM pg_stat_user_tables
ORDER BY last_autovacuum ASC NULLS FIRST
LIMIT 20;

-- Is a worker running now?
SELECT pid, query_start, query
FROM pg_stat_activity
WHERE backend_type = 'autovacuum worker';
```

### 3. Long-running and idle-in-transaction sessions

Long transactions stop vacuum from removing dead rows and can block DDL.

```sql
SELECT pid,
       usename,
       state,
       now() - xact_start AS duration,
       query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY duration DESC;
```

Prevent it with timeouts:

```sql
ALTER SYSTEM SET idle_in_transaction_session_timeout = '15min';
SELECT pg_reload_conf();
```

### 4. Too many connections

```sql
SELECT count(*) AS used,
       current_setting('max_connections')::int AS max,
       round(100.0 * count(*) / current_setting('max_connections')::int, 1) AS pct_used
FROM pg_stat_activity;
```

Alert above 80%. Use a connection pooler such as PgBouncer.

### 5. Disk space full

`pg_database_size()` shows database size, not free disk. Check the OS too:

```bash
df -h /var/lib/pgsql      # data directory mount
df -h /var/lib/pgsql/*/data/pg_wal
```

```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;

-- Temp file usage per database
SELECT datname, temp_files, pg_size_pretty(temp_bytes) AS temp_size
FROM pg_stat_database
ORDER BY temp_bytes DESC;
```

Common causes: WAL pile-up, unused replication slots, runaway temp files, log growth, bloat.

### 6. Table bloat

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_pct
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;
```

Fix with `VACUUM`. To shrink the file on disk, use `pg_repack` or `VACUUM FULL` 🔴
(`VACUUM FULL` takes an exclusive lock).

### 7. Blocking locks

```sql
SELECT blocked.pid AS blocked_pid,
       blocking.pid AS blocking_pid,
       blocking.state AS blocking_state,
       now() - blocked.query_start AS blocked_for,
       blocked.query AS blocked_query,
       blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY (pg_blocking_pids(blocked.pid))
ORDER BY blocked_for DESC;
```

### 8. Unused indexes

```sql
SELECT s.schemaname, s.relname, s.indexrelname,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

### 9. Replication lag

```sql
-- On the primary
SELECT application_name, state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes,
       replay_lag
FROM pg_stat_replication;

-- On the standby
SELECT now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

> On a quiet primary, `replay_delay` keeps growing even though the standby is fine.
> Use `lag_bytes` to confirm.

### 10. WAL directory growth

```sql
SELECT count(*) AS wal_files,
       pg_size_pretty(sum(size)) AS wal_size
FROM pg_ls_waldir();
```

The usual cause is an **inactive replication slot** holding WAL:

```sql
SELECT slot_name, slot_type, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;

-- Drop a slot you are sure is dead 🔴
SELECT pg_drop_replication_slot('slot_name');
```

Also check archiving:

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

---

## Quick alert thresholds

| Check | Warning | Critical |
|---|---|---|
| XID age (`age(datfrozenxid)`) | 1 billion | 1.5 billion |
| Connections used | 80% | 95% |
| Disk used | 80% | 90% |
| Replication lag | 100 MB or 1 min | 1 GB or 10 min |
| Idle in transaction | 15 min | 1 hour |
| Dead tuples on large tables | 10% | 20% |
