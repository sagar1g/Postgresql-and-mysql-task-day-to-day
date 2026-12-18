# PostgreSQL Performance Health Check & Monitoring Tool

A set of SQL checks for assessing the health of a PostgreSQL instance: critical alerts,
connections, locks, slow queries, cache, bloat, vacuum, indexes, disk, replication,
transactions, checkpoints, a summary dashboard and security.

> **Tested against:** PostgreSQL 13 to 17 (notes mark version differences).
> **Run as:** a superuser or a role with `pg_monitor`. Run the per-database checks inside
> **each** application database (`\c dbname`).
> **Read-only:** every query in sections 1 to 14 only reads. Commands marked 🔴 change the system.
> Counters in `pg_stat_*` views are **cumulative since the last stats reset**; compare two
> snapshots over time for rates.

## Table of Contents

1. [Database environment and metadata](#section-1-database-environment-and-metadata)
2. [Critical alerts (P1)](#section-2-critical-alerts-p1)
3. [Connection pool health](#section-3-connection-pool-health)
4. [Lock contention and blocking queries](#section-4-lock-contention-and-blocking-queries)
5. [Query performance and wait events](#section-5-query-performance-and-wait-events)
6. [Buffer cache hit ratio and I/O](#section-6-buffer-cache-hit-ratio-and-io-efficiency)
7. [Table bloat and dead tuples](#section-7-table-bloat-and-dead-tuples)
8. [Vacuum and autovacuum health](#section-8-vacuum-and-autovacuum-health)
9. [Index health and partitioning](#section-9-index-health-and-partitioning)
10. [Disk usage and largest tables](#section-10-disk-usage-and-largest-tables)
11. [Replication health and lag](#section-11-replication-health-and-lag)
12. [Transaction performance and throughput](#section-12-transaction-performance-and-throughput)
13. [Checkpoint and background writer](#section-13-checkpoint-and-background-writer)
14. [Database-wide summary](#section-14-database-wide-summary)
15. [Recommended immediate actions](#section-15-recommended-immediate-actions)
16. [Security and permissions](#section-16-security-and-permissions)
17. [Quick threshold reference](#quick-threshold-reference)

---

## Section 1: Database environment and metadata

```sql
SELECT inet_server_addr()                   AS server_ip,
       inet_server_port()                   AS port,
       version()                            AS postgres_version,
       current_database()                   AS database_name,
       pg_postmaster_start_time()           AS server_start_time,
       now() - pg_postmaster_start_time()   AS uptime,
       pg_is_in_recovery()                  AS is_standby;
```

**Why it matters:** an unexpectedly short uptime means a restart happened (crash, failover or
maintenance). `is_standby = true` tells you which role you are looking at.

---

## Section 2: Critical alerts (P1)

### 2.1 Critical bloat (more than 30% dead tuples)

```sql
SELECT schemaname,
       relname,
       n_live_tup,
       n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_percent,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
  AND n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) > 0.30
ORDER BY dead_percent DESC;
```

**Risk:** slower queries, inefficient indexes, wasted disk, blocked autovacuum.

**Fix:**

```sql
VACUUM (VERBOSE, ANALYZE) schema.table_name;
```

Only if severe, and in a maintenance window 🔴 (takes an `ACCESS EXCLUSIVE` lock, so the table is
unavailable). `pg_repack` rewrites the table with only a brief lock:

```sql
VACUUM FULL schema.table_name;
```

### 2.2 Tables never analyzed (P1)

```sql
SELECT schemaname, relname, last_analyze, last_autoanalyze
FROM pg_stat_user_tables
WHERE last_analyze IS NULL
  AND last_autoanalyze IS NULL
ORDER BY schemaname, relname;
```

**Risk:** without statistics the planner guesses row counts, so it picks bad plans and may skip indexes.

**Fix:** `ANALYZE schema.table_name;`

### 2.3 Stale statistics (more than 20% of rows modified)

```sql
SELECT schemaname,
       relname,
       n_live_tup,
       n_mod_since_analyze,
       round(100.0 * n_mod_since_analyze / n_live_tup, 2) AS stale_percent
FROM pg_stat_user_tables
WHERE n_live_tup > 0
  AND n_mod_since_analyze::numeric / n_live_tup > 0.20
ORDER BY stale_percent DESC;
```

**Fix:** `ANALYZE schema.table_name;`

### 2.4 Foreign keys without a supporting index

```sql
SELECT c.conrelid::regclass AS table_name,
       c.conname            AS constraint_name,
       pg_get_constraintdef(c.oid) AS definition
FROM pg_constraint c
WHERE c.contype = 'f'
  AND NOT EXISTS (
        SELECT 1
        FROM pg_index i
        WHERE i.indrelid = c.conrelid
          AND i.indkey[0] = c.conkey[1]     -- FK's first column leads an index
      )
ORDER BY 1, 2;
```

**Risk:** when a parent row is updated or deleted, PostgreSQL scans the child table. That causes
heavy locking and slow deletes.

**Fix:**

```sql
CREATE INDEX CONCURRENTLY idx_table_fk_column ON schema.table_name (fk_column);
```

> This checks the first FK column only. For multi-column keys, confirm the full column order
> manually.

### 2.5 Transaction ID (XID) wraparound: database level

```sql
SELECT datname,
       age(datfrozenxid) AS xid_age,
       round(100.0 * age(datfrozenxid) / 2147483647, 1) AS pct_to_limit,
       2147483647 - age(datfrozenxid) AS transactions_remaining
FROM pg_database
ORDER BY xid_age DESC;
```

| XID age | Status |
|---|---|
| < 1 billion | Safe |
| 1 to 1.5 billion | **Warning** |
| 1.5 to 2 billion | **Critical** |
| about 2.1 billion | PostgreSQL **stops accepting writes** until a vacuum is run |

Autovacuum starts forced anti-wraparound vacuums at `autovacuum_freeze_max_age` (default 200
million). If `xid_age` is far above that, something is blocking it.

**Fix** (per table is lighter than the whole database):

```sql
VACUUM (FREEZE, VERBOSE) schema.table_name;
```

**Common blockers:** old open transactions, stuck replication slots, orphaned prepared transactions:

```sql
SELECT * FROM pg_prepared_xacts;
```

### 2.6 Wraparound risk: table level

```sql
SELECT c.oid::regclass AS table_name,
       age(c.relfrozenxid) AS xid_age,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS size
FROM pg_class c
WHERE c.relkind IN ('r', 'm', 't')          -- tables, matviews, TOAST
ORDER BY age(c.relfrozenxid) DESC
LIMIT 20;
```

### 2.7 Multixact wraparound risk

```sql
-- Database level
SELECT datname, mxid_age(datminmxid) AS mxid_age
FROM pg_database
ORDER BY mxid_age DESC;

-- Table level
SELECT c.oid::regclass AS table_name,
       mxid_age(c.relminmxid) AS mxid_age
FROM pg_class c
WHERE c.relkind IN ('r', 'm', 't')
ORDER BY mxid_age DESC
LIMIT 20;
```

> Use `mxid_age()`, not `age()`. `age()` measures transaction IDs and gives wrong numbers here.
> High values come from heavy row locking (`SELECT ... FOR SHARE`, foreign keys, subtransactions).
> Treat it like XID age: act well before 1 billion.

**What Section 2 protects against:** silent performance decay, autovacuum failure, table explosion,
planner misestimates and a full write outage. Treat any hit here as a P1.

---

## Section 3: Connection pool health

### 3.1 Utilization versus `max_connections`

```sql
SELECT count(*) AS current_connections,
       current_setting('max_connections')::int AS max_connections,
       round(100.0 * count(*) / current_setting('max_connections')::int, 2) AS utilization_percent
FROM pg_stat_activity
WHERE backend_type = 'client backend';
```

| Utilization | Status |
|---|---|
| < 70% | Safe |
| 70 to 85% | Warning |
| 85 to 95% | High |
| > 95% | **Critical** |

At 100%, new connections are rejected and the application is down. (A few slots are reserved for
superusers via `superuser_reserved_connections`.)

**Fix:** use PgBouncer, fix connection leaks in the application, and raise `max_connections` only as a last
resort because each connection costs memory.

### 3.2 Connection states

```sql
SELECT state, count(*) AS connection_count
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY state
ORDER BY connection_count DESC;
```

| State | Reading |
|---|---|
| high `idle` | pool oversized or not tuned |
| high `idle in transaction` | **dangerous**: bloat, held locks, delayed vacuum |
| high `active` | heavy workload |

### 3.3 Idle connections older than 5 minutes

```sql
SELECT pid, usename, application_name, client_addr, state,
       now() - state_change AS idle_duration
FROM pg_stat_activity
WHERE state = 'idle'
  AND now() - state_change > interval '5 minutes'
ORDER BY idle_duration DESC;
```

**Fix:** configure the pool, or set a server-side limit (PostgreSQL 14+):

```ini
idle_session_timeout = '30min'
```

### 3.4 Idle in transaction for more than 5 minutes (high risk)

```sql
SELECT pid, usename, application_name,
       now() - xact_start   AS transaction_duration,
       now() - state_change AS idle_in_txn_for,
       query AS last_query
FROM pg_stat_activity
WHERE state IN ('idle in transaction', 'idle in transaction (aborted)')
  AND now() - state_change > interval '5 minutes'
ORDER BY idle_in_txn_for DESC;
```

**Risk:** blocks vacuum, causes bloat, holds locks, and can push XID age toward wraparound.

**Prevent:**

```ini
idle_in_transaction_session_timeout = '5min'
```

**Immediate fix** 🔴 (verify the session first):

```sql
SELECT pg_terminate_backend(<pid>);
```

### 3.5 Rollback rate

```sql
SELECT datname, xact_commit, xact_rollback,
       round(100.0 * xact_rollback / nullif(xact_commit + xact_rollback, 0), 2) AS rollback_percent
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY rollback_percent DESC NULLS LAST;
```

| Rollback % | Meaning |
|---|---|
| < 5% | Normal |
| 5 to 20% | Check |
| > 20% | Application issue |
| > 30% | Serious problem |

High rollback usually means constraint violations, application bugs, lock timeouts or deadlocks.

### 3.6 Long-running transactions holding locks

```sql
SELECT a.pid,
       a.usename,
       a.state,
       now() - a.xact_start AS txn_duration,
       array_agg(DISTINCT l.mode) AS lock_modes,
       count(*) AS locks_held,
       left(a.query, 200) AS last_query
FROM pg_stat_activity a
JOIN pg_locks l ON l.pid = a.pid AND l.granted
WHERE a.xact_start < now() - interval '5 minutes'
  AND a.pid <> pg_backend_pid()
GROUP BY a.pid, a.usename, a.state, a.xact_start, a.query
ORDER BY txn_duration DESC;
```

### What a healthy system looks like

- Utilization below 70%
- Very few `idle in transaction` sessions
- Rollback rate below 5%
- No transactions open for more than a few minutes
- No connection idle for 10 to 15 minutes or more

---

## Section 4: Lock contention and blocking queries

### 4.1 Who is blocking whom

```sql
SELECT blocked.pid               AS blocked_pid,
       blocked.usename           AS blocked_user,
       blocked.application_name  AS blocked_app,
       blocked.query             AS blocked_query,
       now() - blocked.query_start AS blocked_for,
       blocking.pid              AS blocking_pid,
       blocking.usename          AS blocking_user,
       blocking.application_name AS blocking_app,
       blocking.state            AS blocking_state,
       blocking.query            AS blocking_query,
       now() - blocking.xact_start AS blocking_txn_age
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY (pg_blocking_pids(blocked.pid))
ORDER BY blocked_for DESC;
```

`pg_blocking_pids()` handles every lock type correctly, so no manual `pg_locks` join is needed.

| Column | Meaning |
|---|---|
| `blocked_pid` | session that is waiting |
| `blocking_pid` | session holding the lock |
| `blocked_for` | how long the victim has waited |
| `blocking_state` | `idle in transaction` here is a red flag |

**Dangerous when:** blocking lasts more than 30 seconds (web apps) or 2 to 3 minutes (critical
workloads), many sessions queue behind one blocker, or the blocker is idle in a transaction.

**Emergency fix** 🔴 (verify before killing in production):

```sql
SELECT pg_terminate_backend(<blocking_pid>);
```

### 4.2 Lock summary by type and mode

```sql
SELECT locktype, mode, granted, count(*) AS lock_count
FROM pg_locks
GROUP BY locktype, mode, granted
ORDER BY lock_count DESC;
```

| Normal | Mode |
|---|---|
| `AccessShareLock` | plain `SELECT` |
| `RowExclusiveLock` | `INSERT` / `UPDATE` / `DELETE` |

| Dangerous | Why |
|---|---|
| `AccessExclusiveLock` | blocks everything: `ALTER TABLE`, `VACUUM FULL`, `REINDEX`, `DROP` |
| `ExclusiveLock` | heavy locking |
| `ShareRowExclusiveLock` | schema-level risk |
| any lock with `granted = false` | someone is waiting |

### 4.3 Sessions waiting for locks right now

```sql
SELECT pid, usename, wait_event_type, wait_event,
       now() - state_change AS waiting_for,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock'
ORDER BY waiting_for DESC;
```

### Common real-world lock scenarios

- A developer runs `ALTER TABLE` during business hours.
- The application opens a transaction and never commits.
- A long reporting query blocks updates.
- `VACUUM FULL` runs during production traffic.

Healthy: very few lock waits, no long blocking chains, no `AccessExclusiveLock` at peak hours.

> Run DDL with `SET lock_timeout = '5s';` so it fails fast instead of queueing behind a long
> transaction and blocking everyone else.

---

## Section 5: Query performance and wait events

### 5.1 `pg_stat_statements` status

```sql
SELECT extname, extversion FROM pg_extension WHERE extname = 'pg_stat_statements';
SHOW shared_preload_libraries;
```

No rows means the extension is not installed in this database. Without it you have no history
of slow queries, average times or call counts.

**Enable:**

```ini
# postgresql.conf (needs a restart)
shared_preload_libraries = 'pg_stat_statements'
```

```sql
CREATE EXTENSION pg_stat_statements;
```

### 5.2 Slow queries (average over 100 ms)

```sql
SELECT left(query, 200) AS query,
       calls,
       round(mean_exec_time::numeric, 2)  AS avg_exec_ms,
       round(total_exec_time::numeric, 2) AS total_exec_ms,
       rows
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC
LIMIT 20;
```

Also rank by **total** time, which shows what really loads the server:

```sql
SELECT left(query, 200) AS query, calls,
       round(total_exec_time::numeric, 2) AS total_exec_ms,
       round(mean_exec_time::numeric, 2)  AS avg_exec_ms
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

| Pattern | Meaning |
|---|---|
| high average and high calls | major bottleneck |
| high `total_exec_ms` | biggest consumer of execution time |
| many `rows` per call | possible missing index or over-fetching |

### 5.3 Active queries running over 30 seconds

```sql
SELECT pid, usename,
       now() - query_start AS runtime,
       wait_event_type, wait_event,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE state = 'active'
  AND pid <> pg_backend_pid()
  AND now() - query_start > interval '30 seconds'
ORDER BY runtime DESC;
```

### 5.4 Prepared statements (current session only)

```sql
SELECT count(*) AS prepared_statements_in_this_session FROM pg_prepared_statements;
```

> ⚠️ `pg_prepared_statements` only shows statements of **your own session**. It cannot detect
> leaks in other connections. To find a leak, check the application or pooler (PgBouncer
> `SHOW STATS`, driver settings) and look for backends with unusually high memory in the OS
> (`ps`, `smem`). A leak is likely when one long-lived connection holds hundreds or thousands
> of statements.

### 5.5 Wait events

```sql
SELECT wait_event_type, wait_event, count(*) AS session_count
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND wait_event IS NOT NULL
GROUP BY wait_event_type, wait_event
ORDER BY session_count DESC;
```

| `wait_event_type` | Meaning |
|---|---|
| `Lock` | lock contention |
| `IO` | disk bottleneck |
| `LWLock` | internal contention |
| `BufferPin` | long-running cursor or query blocking cleanup |
| `Client` | waiting on the application or network |
| `IPC` / `Timeout` | inter-process or timer waits |
| *(NULL while active)* | running on CPU |

**Active queries with their wait:**

```sql
SELECT pid, usename, wait_event_type, wait_event,
       now() - query_start AS runtime,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE state = 'active'
  AND wait_event IS NOT NULL
  AND pid <> pg_backend_pid()
ORDER BY runtime DESC;
```

**Top 20 longest-waiting sessions:**

```sql
SELECT pid, usename, wait_event_type, wait_event, state,
       now() - state_change AS in_state_for,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND wait_event IS NOT NULL
  AND state <> 'idle'
ORDER BY in_state_for DESC
LIMIT 20;
```

### 5.6 I/O timing

```sql
SHOW track_io_timing;
```

If `off`, the timing columns below stay at zero. Enable it (small overhead on most systems):

```sql
ALTER SYSTEM SET track_io_timing = on;
SELECT pg_reload_conf();
```

```sql
SELECT datname, blk_read_time, blk_write_time
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY blk_read_time DESC;
```

High values point to a disk bottleneck, a poor cache hit ratio or large sequential scans.
On PostgreSQL 16+, `pg_stat_io` gives a finer breakdown by backend type and context:

```sql
SELECT backend_type, object, context, reads, writes, read_time, write_time
FROM pg_stat_io
WHERE reads > 0 OR writes > 0
ORDER BY coalesce(read_time, 0) + coalesce(write_time, 0) DESC
LIMIT 20;
```

---

## Section 6: Buffer cache hit ratio and I/O efficiency

> These ratios only count hits in `shared_buffers`. Blocks served from the OS page cache still
> count as "reads", so a lower ratio is not always real disk I/O.

### 6.1 Overall cache performance

```sql
SELECT datname, blks_hit, blks_read,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_ratio_percent
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY cache_hit_ratio_percent ASC NULLS LAST;
```

| Cache hit ratio | Status |
|---|---|
| > 99% | Excellent (OLTP) |
| 95 to 99% | Good |
| 90 to 95% | Moderate |
| < 90% | Disk-heavy workload |
| < 80% | Serious performance issue |

**Fix options:** raise `shared_buffers`, add RAM, add indexes, reduce sequential scans, optimise queries.

### 6.2 Worst tables by cache hit ratio

```sql
SELECT schemaname, relname, heap_blks_read, heap_blks_hit,
       round(100.0 * heap_blks_hit / nullif(heap_blks_hit + heap_blks_read, 0), 2) AS table_cache_hit_ratio,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_statio_user_tables
WHERE heap_blks_read > 0
ORDER BY table_cache_hit_ratio ASC
LIMIT 20;
```

| Ratio | Meaning |
|---|---|
| > 99% | Healthy |
| 90 to 99% | Acceptable |
| < 90% | Disk-heavy table |
| < 80% | Likely missing index |

### 6.3 Index cache hit ratio

```sql
SELECT schemaname, relname, idx_blks_read, idx_blks_hit,
       round(100.0 * idx_blks_hit / nullif(idx_blks_hit + idx_blks_read, 0), 2) AS index_cache_hit_ratio
FROM pg_statio_user_tables
WHERE idx_blks_read > 0
ORDER BY index_cache_hit_ratio ASC
LIMIT 20;
```

### 6.4 Instance-wide heap cache summary

```sql
SELECT sum(heap_blks_hit)  AS total_heap_hits,
       sum(heap_blks_read) AS total_heap_reads,
       round(100.0 * sum(heap_blks_hit) / nullif(sum(heap_blks_hit) + sum(heap_blks_read), 0), 2) AS overall_heap_cache_ratio
FROM pg_statio_user_tables;
```

**Scenarios:**

- Overall ratio around 85%: `shared_buffers` too small, heavy reporting or a disk bottleneck.
- One table at 70%: missing index, a full table scan query or a large analytical query.

**Targets (OLTP):** overall above 99%, table level above 95%, index above 99%.
For analytics, 90 to 95% can be acceptable.

---

## Section 7: Table bloat and dead tuples

### 7.1 Most bloated tables (dead tuple %)

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_tuple_percent,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       last_autovacuum, last_vacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY dead_tuple_percent DESC
LIMIT 20;
```

| Dead tuple % | Status |
|---|---|
| < 5% | Healthy |
| 5 to 10% | Normal |
| 10 to 20% | Moderate |
| 20 to 30% | Warning |
| > 30% | **Critical** |

### 7.2 Estimated wasted space (rough)

```sql
SELECT schemaname, relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_percent,
       pg_size_pretty((pg_total_relation_size(relid)
                       * n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0))::bigint) AS estimated_bloat_size
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY pg_total_relation_size(relid) * n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) DESC NULLS LAST
LIMIT 20;
```

> This is an estimate based on tuple counts and total size (indexes included). For exact bloat use
> `pgstattuple`: `CREATE EXTENSION pgstattuple; SELECT * FROM pgstattuple('schema.table');`
> (or `pgstattuple_approx()` on large tables).

**Prioritise by wasted size.** A 15% dead ratio on a 500 GB table is far more serious than 60% on a 10 MB table.

### 7.3 Fixes

```sql
-- Safe, online
VACUUM (VERBOSE, ANALYZE) schema.table_name;

-- Aggressive 🔴 (ACCESS EXCLUSIVE lock; prefer pg_repack in production)
VACUUM FULL schema.table_name;
```

**If dead tuples keep growing**, check autovacuum:

```sql
SHOW autovacuum;
SHOW autovacuum_vacuum_scale_factor;     -- default 0.2
SHOW autovacuum_analyze_scale_factor;    -- default 0.1
SHOW autovacuum_vacuum_threshold;        -- default 50
```

For a large, busy table the default 20% scale factor triggers vacuum far too late. Tune per table:

```sql
ALTER TABLE schema.big_table SET (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_analyze_scale_factor = 0.01
);
```

**Targets:** dead tuples below 10%, autovacuum running regularly, no table above 20% for long.

---

## Section 8: Vacuum and autovacuum health

### 8.1 Vacuum health score

```sql
SELECT count(*) FILTER (WHERE n_dead_tup > 0) AS tables_with_dead_tuples,
       count(*) FILTER (
         WHERE n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) > 0.20
       ) AS high_bloat_tables,
       count(*) FILTER (WHERE last_autovacuum IS NULL) AS never_autovacuumed_tables
FROM pg_stat_user_tables;
```

| Condition | Status |
|---|---|
| `high_bloat_tables = 0` | Healthy |
| a few | Warning |
| many | Poor vacuum performance |
| many `never_autovacuumed` | Possible misconfiguration (or the tables are static) |

### 8.2 Maintenance running now

```sql
SELECT pid, datname, usename, backend_type,
       now() - query_start AS runtime,
       left(query, 150) AS query
FROM pg_stat_activity
WHERE backend_type = 'autovacuum worker'
   OR query ILIKE 'vacuum%'
   OR query ILIKE 'analyze%'
ORDER BY runtime DESC;
```

Progress of each vacuum:

```sql
SELECT pid, relid::regclass AS table_name, phase,
       heap_blks_scanned, heap_blks_vacuumed, heap_blks_total
FROM pg_stat_progress_vacuum;
```

A vacuum running for hours may be blocked, working on a huge table, or limited by I/O. If you never see autovacuum
workers, check configuration.

### 8.3 High-churn tables

```sql
SELECT schemaname, relname, n_tup_ins, n_tup_upd, n_tup_del,
       n_tup_ins + n_tup_upd + n_tup_del AS total_modifications,
       n_live_tup,
       round(100.0 * (n_tup_ins + n_tup_upd + n_tup_del) / nullif(n_live_tup, 0), 2) AS modification_percent
FROM pg_stat_user_tables
WHERE n_live_tup > 0
ORDER BY total_modifications DESC
LIMIT 20;
```

| `modification_percent` | Meaning |
|---|---|
| < 10% | Low change |
| 10 to 50% | Moderate |
| > 50% | High churn |
| > 100% | Extremely volatile |

> Counters are cumulative since the last stats reset, so percentages are only comparable on tables
> with a similar history. High churn plus infrequent vacuum leads to bloat.

### 8.4 Tables closest to freeze age

```sql
SELECT c.oid::regclass AS table_name, age(c.relfrozenxid) AS xid_age
FROM pg_class c
WHERE c.relkind IN ('r', 'm', 't')
ORDER BY xid_age DESC
LIMIT 20;
```

### 8.5 Configuration checks

```sql
SHOW autovacuum;
SHOW autovacuum_vacuum_scale_factor;
SHOW autovacuum_analyze_scale_factor;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_max_workers;
```

**Real failure patterns**

1. Autovacuum off: massive bloat, then wraparound shutdown.
2. Busy table with the default 0.2 scale factor: vacuum triggers too late.
3. Long-running transaction: dead tuples cannot be removed and pile up.

**Healthy:** autovacuum on, no table above 20% dead tuples, none near wraparound age, visible regular
autovacuum activity, high-churn tables tuned individually.

---

## Section 9: Index health and partitioning

### 9.1 Unused indexes (candidates to drop)

```sql
SELECT s.schemaname,
       s.relname      AS table_name,
       s.indexrelname AS index_name,
       s.idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS index_size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique              -- keep primary key and unique constraints
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

**Before dropping, check:** does it back a foreign key lookup, were stats recently reset, is the workload
seasonal (month-end jobs), and are replicas using it (`idx_scan` is per server).

### 9.2 Low-usage indexes

```sql
SELECT schemaname, relname AS table_name, indexrelname AS index_name, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan > 0 AND idx_scan < 50
ORDER BY idx_scan ASC;
```

Possible causes: over-indexing, a non-selective index, wrong column order.

### 9.3 Tables that probably need an index

```sql
SELECT schemaname, relname, seq_scan, coalesce(idx_scan, 0) AS idx_scan, n_live_tup
FROM pg_stat_user_tables
WHERE seq_scan > coalesce(idx_scan, 0)
  AND n_live_tup > 10000
ORDER BY seq_scan DESC
LIMIT 20;
```

> `coalesce` matters: a table with **no** indexes has `idx_scan = NULL`, and a plain comparison
> would silently skip exactly the tables that most need an index.

### 9.4 Sequential scan percentage

```sql
SELECT schemaname, relname, seq_scan, coalesce(idx_scan, 0) AS idx_scan,
       round(100.0 * seq_scan / nullif(seq_scan + coalesce(idx_scan, 0), 0), 2) AS seq_scan_percent
FROM pg_stat_user_tables
WHERE n_live_tup > 10000
ORDER BY seq_scan_percent DESC NULLS LAST;
```

| `seq_scan_percent` | Meaning |
|---|---|
| < 30% | Healthy |
| 30 to 60% | Review |
| > 70% | Likely missing index |

Small tables are often scanned sequentially on purpose, which is why the filter excludes them.

### 9.5 Index efficiency (rows read versus fetched)

```sql
SELECT schemaname, relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch,
       round(100.0 * idx_tup_fetch / nullif(idx_tup_read, 0), 2) AS fetch_ratio_percent
FROM pg_stat_user_indexes
WHERE idx_scan > 0
ORDER BY fetch_ratio_percent ASC NULLS LAST
LIMIT 20;
```

| Fetch ratio | Meaning |
|---|---|
| > 90% | Very efficient |
| 70 to 90% | Acceptable |
| < 50% | Poor selectivity |

> Treat this as a hint, not proof. `idx_tup_fetch` counts only simple index scans, so bitmap and
> index-only scans make the ratio look worse than it is. Confirm with `EXPLAIN (ANALYZE, BUFFERS)`.

### 9.6 Duplicate indexes

```sql
SELECT indrelid::regclass AS table_name,
       array_agg(indexrelid::regclass ORDER BY indexrelid) AS duplicate_indexes
FROM pg_index
GROUP BY indrelid, indkey, indclass, indoption,
         coalesce(indexprs::text, ''), coalesce(indpred::text, '')
HAVING count(*) > 1;
```

Grouping on `indkey` alone would wrongly flag expression and partial indexes as duplicates, so this also compares
operator class, sort options, expressions and predicates.

**Risk:** double write cost, double vacuum cost, wasted disk.

### 9.7 Partitioning health

Partitioned tables summary:

```sql
SELECT pt.partrelid::regclass AS partitioned_table,
       count(i.inhrelid)      AS partition_count
FROM pg_partitioned_table pt
LEFT JOIN pg_inherits i ON i.inhparent = pt.partrelid
GROUP BY pt.partrelid
ORDER BY partition_count DESC;
```

Partition size imbalance:

```sql
SELECT i.inhparent::regclass AS parent_table,
       i.inhrelid::regclass  AS partition_name,
       pg_size_pretty(pg_total_relation_size(i.inhrelid)) AS partition_size,
       pg_total_relation_size(i.inhrelid) AS size_bytes
FROM pg_inherits i
JOIN pg_class c ON c.oid = i.inhrelid AND c.relispartition
ORDER BY parent_table::text, size_bytes DESC;
```

One huge partition with many small ones means poor pruning.

Partitions without any index:

```sql
SELECT i.inhparent::regclass AS parent_table,
       i.inhrelid::regclass  AS partition_name
FROM pg_inherits i
JOIN pg_class c ON c.oid = i.inhrelid AND c.relispartition AND c.relkind = 'r'
WHERE NOT EXISTS (SELECT 1 FROM pg_index x WHERE x.indrelid = i.inhrelid);
```

Partition boundaries:

```sql
SELECT c.oid::regclass AS partition_name,
       pg_get_expr(c.relpartbound, c.oid) AS partition_bound
FROM pg_class c
WHERE c.relispartition
ORDER BY 1;
```

**Healthy:** no unused large indexes, reasonable sequential scan %, no duplicates, balanced partitions,
every partition indexed.

---

## Section 10: Disk usage and largest tables

### 10.1 Largest tables

```sql
SELECT schemaname,
       relname AS table_name,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_size_pretty(pg_relation_size(relid))       AS table_size,
       pg_size_pretty(pg_indexes_size(relid))        AS index_size,
       pg_size_pretty(pg_total_relation_size(relid) - pg_relation_size(relid) - pg_indexes_size(relid)) AS toast_and_other,
       pg_total_relation_size(relid) AS total_size_bytes
FROM pg_statio_user_tables
ORDER BY total_size_bytes DESC
LIMIT 20;
```

| Scenario | Possible cause |
|---|---|
| index size greater than table size | over-indexing, duplicate or very wide composite indexes |
| huge table, small indexes | missing indexes, heavy sequential scan workload |
| same table growing every week | bloat or workload growth; monitor it |

### 10.2 Largest indexes

```sql
SELECT schemaname, relname AS table_name, indexrelname AS index_name,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
       idx_scan
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC
LIMIT 20;
```

A large index with `idx_scan = 0` is pure waste.

### 10.3 JSONB columns and the right index

List JSONB columns:

```sql
SELECT table_schema, table_name, column_name
FROM information_schema.columns
WHERE data_type = 'jsonb'
  AND table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY table_schema, table_name;
```

JSONB columns with **no GIN index on that column**:

```sql
SELECT n.nspname AS table_schema, c.relname AS table_name, a.attname AS column_name
FROM pg_attribute a
JOIN pg_class c     ON c.oid = a.attrelid AND c.relkind IN ('r', 'p')
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE a.atttypid = 'jsonb'::regtype
  AND NOT a.attisdropped
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
  AND NOT EXISTS (
        SELECT 1
        FROM pg_index i
        JOIN pg_class ic ON ic.oid = i.indexrelid
        JOIN pg_am am    ON am.oid = ic.relam
        WHERE i.indrelid = c.oid
          AND am.amname = 'gin'
          AND a.attnum = ANY (i.indkey::int2[])
      )
ORDER BY 1, 2, 3;
```

**Match the index to the query:**

| Query style | Index that helps |
|---|---|
| `WHERE data @> '{"status":"paid"}'`, `data ? 'key'` | `GIN (data)` or `GIN (data jsonb_path_ops)` |
| `WHERE data->>'status' = 'paid'` | **B-tree expression index** on `((data->>'status'))` |

```sql
-- Containment and key-exists queries
CREATE INDEX CONCURRENTLY idx_t_data_gin ON schema.table_name USING gin (data jsonb_path_ops);

-- Equality on one extracted key
CREATE INDEX CONCURRENTLY idx_t_data_status ON schema.table_name ((data->>'status'));
```

> A GIN index does **not** speed up `data->>'key' = 'value'`. Either rewrite the query as
> `data @> '{"key":"value"}'` or add the expression index. A table with a GIN index is not
> automatically fine, so check the query shape.

Find JSON-heavy slow queries (needs `pg_stat_statements`):

```sql
SELECT left(query, 200) AS query, calls, round(mean_exec_time::numeric, 2) AS mean_ms
FROM pg_stat_statements
WHERE query ILIKE '%->%'
ORDER BY mean_exec_time DESC
LIMIT 20;
```

**Healthy disk environment:** no table dominating storage unexpectedly, index size usually below table size, no large
unused indexes, JSONB properly indexed, growth monitored.

**Real issues this finds:** a 500 GB index never used, a JSONB filter causing a 5-second API delay, a table growing
10 GB per week, duplicate indexes doubling storage.

---

## Section 11: Replication health and lag

Run on the **primary** unless stated. Applies to streaming replication, RDS/Aurora, Azure Flexible
Server, Cloud SQL and self-managed HA.

### 11.1 Replication status (bytes and time)

```sql
SELECT application_name, client_addr, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn))   AS send_lag_size,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), write_lsn))  AS write_lag_size,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), flush_lsn))  AS flush_lag_size,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replay_lag_size,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

| Replay lag (size) | Status |
|---|---|
| < 10 MB | Healthy |
| 10 to 100 MB | Monitor |
| > 100 MB | Warning |
| > 1 GB | **Critical** |

A time lag above 30 seconds is concerning on OLTP systems.

**Common causes:** network latency, slow standby disk, heavy read load, or a long query on the standby.

### 11.2 Replication slots and WAL retention

```sql
SELECT slot_name, slot_type, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal,
       restart_lsn
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC NULLS LAST;
```

**Danger:** an inactive slot with large retained WAL makes the WAL directory grow until the disk fills and the database
crashes. Investigate immediately when retained WAL reaches several GB.

Remove a slot you are sure is dead 🔴:

```sql
SELECT pg_drop_replication_slot('slot_name');
```

Safety net (PostgreSQL 13+):

```ini
max_slot_wal_keep_size = '100GB'
```

### 11.3 WAL archive status

```sql
SELECT archived_count, failed_count,
       last_archived_wal, last_archived_time,
       last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

| Condition | Meaning |
|---|---|
| `failed_count` increasing | archive command is failing |
| `last_failed_time` recent | current problem |
| `archived_count` increasing | healthy |

Failed archiving breaks point-in-time recovery, invalidates the backup chain and can make WAL accumulate.

### 11.4 WAL generation rate

```sql
SHOW wal_level;      -- must be 'replica' or 'logical' for replication
```

Average WAL rate since the WAL statistics were last reset (PostgreSQL 14+):

```sql
SELECT stats_reset,
       pg_size_pretty(wal_bytes::bigint) AS wal_generated,
       pg_size_pretty((wal_bytes / nullif(extract(epoch FROM now() - stats_reset), 0))::bigint) AS wal_per_second
FROM pg_stat_wal;
```

For the rate over a specific window, take two samples and subtract:

```sql
-- Sample 1 (note the LSN and time)
SELECT pg_current_wal_lsn() AS lsn, now() AS ts;

-- ... wait 60 seconds ...

-- Sample 2, then compute the difference
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '<LSN_FROM_SAMPLE_1>')) AS wal_in_window;
```

> `pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')` gives the total WAL since the cluster was created, not
> since a stats reset, so it is not a rate. `pg_current_wal_lsn()` also errors on a standby.

High WAL generation points to heavy writes, large updates, bulk loads, index rebuilds or autovacuum.
High WAL plus high replication lag means the standby cannot keep up.

### 11.5 Standby checks (run on the standby)

```sql
SELECT pg_is_in_recovery();                         -- true = standby

SELECT pg_last_wal_receive_lsn(),
       pg_last_wal_replay_lsn(),
       pg_last_xact_replay_timestamp(),
       now() - pg_last_xact_replay_timestamp() AS replication_delay;
```

> On an idle primary, `replication_delay` keeps growing because no new transactions arrive. Confirm with the
> byte lag from 11.1.

**Healthy:** replay lag near zero, no inactive slots, small retained WAL, zero archive failures, stable WAL rate.

**Real failures this catches:** an inactive logical slot grows WAL to 500 GB, a slow standby disk causes 10 GB lag,
a broken archive command makes PITR unusable, a network issue stalls replication, a bulk UPDATE spikes WAL.

---

## Section 12: Transaction performance and throughput

### 12.1 Commit, rollback, deadlocks, conflicts

```sql
SELECT datname, xact_commit, xact_rollback, deadlocks, conflicts,
       round(100.0 * xact_rollback / nullif(xact_commit + xact_rollback, 0), 2) AS rollback_percent
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY rollback_percent DESC NULLS LAST;
```

| Rollback % | Meaning |
|---|---|
| < 5% | Normal |
| 5 to 20% | Moderate |
| > 20% | Application issue |
| > 30% | Serious problem |

**Deadlocks above 0 deserve investigation.** Even a few per hour can mean bad transaction ordering, missing
indexes or long transactions. Track the counter over time:

```sql
SELECT now() AS check_time, datname, deadlocks
FROM pg_stat_database
WHERE deadlocks > 0;
```

Also make sure the log captures the details:

```sql
SHOW log_lock_waits;      -- should be on
SHOW deadlock_timeout;    -- default 1s
```

### 12.2 Transactions per second (average since reset)

```sql
SELECT datname,
       xact_commit + xact_rollback AS total_transactions,
       round(extract(epoch FROM now() - stats_reset)) AS seconds_since_reset,
       round((xact_commit + xact_rollback) / nullif(extract(epoch FROM now() - stats_reset), 0), 2) AS transactions_per_second
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY transactions_per_second DESC NULLS LAST;
```

| TPS | Workload |
|---|---|
| < 50 | Light |
| 50 to 500 | Moderate |
| 500 to 2000 | High |
| > 2000 | Very high |

This is an average since the last reset. For current load, sample the counters twice and divide the difference by the
interval.

### 12.3 Standby conflicts (run on the standby)

```sql
SELECT datname, confl_tablespace, confl_lock, confl_snapshot, confl_bufferpin, confl_deadlock
FROM pg_stat_database_conflicts
WHERE datname IS NOT NULL;
```

| Column | Meaning |
|---|---|
| `confl_lock` | query cancelled by a lock replayed from the primary |
| `confl_snapshot` | query cancelled because vacuum cleanup on the primary removed rows it needed |
| `confl_bufferpin` | query cancelled to free a pinned buffer |
| `confl_deadlock` | query cancelled to resolve a deadlock with recovery |

Mitigate with `hot_standby_feedback = on` (bloats the primary) or a larger `max_standby_streaming_delay`.

### 12.4 Longest open transactions

```sql
SELECT pid, usename, state,
       now() - xact_start AS txn_duration,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
  AND pid <> pg_backend_pid()
ORDER BY txn_duration DESC
LIMIT 20;
```

Long open transactions block vacuum, increase bloat, raise wraparound risk and cause deadlocks.

**Failure patterns:** 40% rollback means an application bug, daily-increasing deadlocks mean a missing index, high
standby conflicts mean read queries are too long, and a long open transaction blocks autovacuum.

---

## Section 13: Checkpoint and background writer

Poor checkpoint tuning causes latency spikes, I/O bursts, replication lag and WAL pressure.

### 13.1 PostgreSQL 17 and newer

```sql
SELECT num_timed, num_requested, write_time, sync_time, buffers_written, stats_reset
FROM pg_stat_checkpointer;
```

| Column | Meaning |
|---|---|
| `num_timed` | checkpoints triggered by `checkpoint_timeout` |
| `num_requested` | forced checkpoints (WAL filling up) |
| `write_time` / `sync_time` | milliseconds spent writing / syncing |
| `buffers_written` | buffers written by checkpoints |

Forced checkpoint ratio:

```sql
SELECT num_timed, num_requested,
       round(100.0 * num_requested / nullif(num_timed + num_requested, 0), 2) AS forced_checkpoint_percent
FROM pg_stat_checkpointer;
```

### 13.2 PostgreSQL 12 to 16

```sql
SELECT checkpoints_timed, checkpoints_req,
       checkpoint_write_time, checkpoint_sync_time,
       buffers_checkpoint, buffers_clean, buffers_backend, buffers_backend_fsync,
       stats_reset
FROM pg_stat_bgwriter;
```

Forced checkpoint ratio:

```sql
SELECT checkpoints_timed, checkpoints_req,
       round(100.0 * checkpoints_req / nullif(checkpoints_timed + checkpoints_req, 0), 2) AS forced_checkpoint_percent
FROM pg_stat_bgwriter;
```

| % forced | Status |
|---|---|
| < 5% | Healthy |
| 5 to 20% | Monitor |
| > 20% | Misconfigured |
| > 40% | Serious issue |

Backend write pressure:

```sql
SELECT buffers_checkpoint, buffers_clean, buffers_backend,
       round(100.0 * buffers_backend / nullif(buffers_checkpoint + buffers_clean + buffers_backend, 0), 2) AS backend_write_percent
FROM pg_stat_bgwriter;
```

A high `backend_write_percent` means the background writer is not keeping up, so client sessions write dirty buffers
themselves and queries slow down.

### 13.3 Backend writes on PostgreSQL 16 and newer

In 17+, `buffers_backend` moved out of `pg_stat_bgwriter`. Use `pg_stat_io`:

```sql
SELECT round(100.0 * sum(writes) FILTER (WHERE backend_type = 'client backend')
             / nullif(sum(writes), 0), 2) AS backend_write_percent
FROM pg_stat_io
WHERE object = 'relation';
```

### 13.4 Settings to review

```sql
SHOW checkpoint_timeout;
SHOW max_wal_size;
SHOW min_wal_size;
SHOW checkpoint_completion_target;
```

Baseline: `checkpoint_completion_target = 0.9`, `max_wal_size` large enough that most checkpoints are timed.
Also enable `log_checkpoints = on` to see each checkpoint in the log.

**Causes of too many forced checkpoints:** small `max_wal_size`, heavy updates, large bulk loads, anti-wraparound
vacuum, index rebuilds.

**Failure patterns:** `checkpoints_req` rising fast, very high `sync_time` (slow disk), high backend writes, replication
lag during checkpoints.

**Healthy:** mostly timed checkpoints, stable write and sync times, low backend writes, no latency spikes.

---

## Section 14: Database-wide summary

### 14.1 Overview (user tables and size)

```sql
SELECT current_database() AS database_name,
       count(*) AS total_tables,
       pg_size_pretty(pg_database_size(current_database())) AS total_database_size
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'p')
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
  AND n.nspname NOT LIKE 'pg\_toast%';
```

### 14.2 Overall dead tuple percentage

```sql
SELECT sum(n_live_tup) AS total_live_rows,
       sum(n_dead_tup) AS total_dead_rows,
       round(100.0 * sum(n_dead_tup) / nullif(sum(n_live_tup + n_dead_tup), 0), 2) AS overall_dead_percent
FROM pg_stat_user_tables;
```

| Dead % | Status |
|---|---|
| < 5% | Excellent |
| 5 to 10% | Healthy |
| 10 to 20% | Monitor |
| > 20% | Vacuum issue |
| > 30% | Critical |

### 14.3 Issue counter

```sql
WITH critical_bloat AS (
    SELECT count(*) AS cnt
    FROM pg_stat_user_tables
    WHERE n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) > 0.30
),
never_analyzed AS (
    SELECT count(*) AS cnt
    FROM pg_stat_user_tables
    WHERE last_analyze IS NULL AND last_autoanalyze IS NULL
),
high_seq_scan AS (
    SELECT count(*) AS cnt
    FROM pg_stat_user_tables
    WHERE seq_scan > coalesce(idx_scan, 0) AND n_live_tup > 10000
)
SELECT (SELECT cnt FROM critical_bloat)  AS critical_bloat_tables,
       (SELECT cnt FROM never_analyzed)  AS never_analyzed_tables,
       (SELECT cnt FROM high_seq_scan)   AS high_seq_scan_tables;
```

### 14.4 Executive summary (single row) with health status

```sql
WITH tbl AS (
    SELECT count(*) AS total_tables
    FROM pg_class c
    JOIN pg_namespace n ON n.oid = c.relnamespace
    WHERE c.relkind IN ('r', 'p')
      AND n.nspname NOT IN ('pg_catalog', 'information_schema')
      AND n.nspname NOT LIKE 'pg\_toast%'
),
dead AS (
    SELECT sum(n_live_tup) AS live,
           sum(n_dead_tup) AS dead,
           count(*) FILTER (
             WHERE n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) > 0.30
           ) AS critical_bloat_tables
    FROM pg_stat_user_tables
),
calc AS (
    SELECT tbl.total_tables,
           dead.critical_bloat_tables,
           round(100.0 * dead.dead / nullif(dead.live + dead.dead, 0), 2) AS overall_dead_percent
    FROM tbl, dead
)
SELECT current_database() AS database_name,
       total_tables,
       pg_size_pretty(pg_database_size(current_database())) AS database_size,
       overall_dead_percent,
       critical_bloat_tables,
       CASE WHEN overall_dead_percent < 5  THEN 'EXCELLENT'
            WHEN overall_dead_percent < 10 THEN 'GOOD'
            WHEN overall_dead_percent < 20 THEN 'WARNING'
            ELSE 'CRITICAL' END AS health_status
FROM calc;
```

Example output:

| database_name | total_tables | database_size | overall_dead_percent | critical_bloat_tables | health_status |
|---|---|---|---|---|---|
| prod_db | 245 | 120 GB | 12.4 | 4 | WARNING |

One row answers "is the database healthy?" for management: size, dead %, issue count and status.

---

## Section 15: Recommended immediate actions

| Priority | Issue | Action |
|---|---|---|
| **P1** | Tables never analyzed | `ANALYZE schema.table;` |
| **P1** | Critical bloat (> 30%) | `VACUUM (VERBOSE, ANALYZE) schema.table;` |
| **P2** | Very stale stats (> 20% modified) | `ANALYZE schema.table;` |
| **P3** | Moderate bloat (10 to 30%) | `VACUUM (ANALYZE) schema.table;` |
| **P4** | Minor issues | schedule for the next maintenance window |

**Generate the commands:**

```sql
WITH t AS (
    SELECT schemaname, relname, n_live_tup, n_mod_since_analyze, last_analyze, last_autoanalyze,
           n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) AS dead_ratio
    FROM pg_stat_user_tables
)
SELECT priority, command
FROM (
    SELECT 1 AS ord, 'P1 never analyzed' AS priority,
           format('ANALYZE %I.%I;', schemaname, relname) AS command
    FROM t WHERE last_analyze IS NULL AND last_autoanalyze IS NULL
  UNION ALL
    SELECT 1, 'P1 critical bloat > 30%',
           format('VACUUM (VERBOSE, ANALYZE) %I.%I;', schemaname, relname)
    FROM t WHERE dead_ratio > 0.30
  UNION ALL
    SELECT 2, 'P2 stale stats > 20%',
           format('ANALYZE %I.%I;', schemaname, relname)
    FROM t WHERE n_live_tup > 0 AND n_mod_since_analyze::numeric / n_live_tup > 0.20
  UNION ALL
    SELECT 3, 'P3 moderate bloat 10-30%',
           format('VACUUM (ANALYZE) %I.%I;', schemaname, relname)
    FROM t WHERE dead_ratio > 0.10 AND dead_ratio <= 0.30
) x
ORDER BY ord, priority, command;
```

> Review the generated list before running it, and run large tables off-peak. `VACUUM` cannot run inside a
> transaction block, so execute the statements one at a time (or use `\gexec` in `psql`).

---

## Section 16: Security and permissions

> The original document listed these topics without queries. The queries below are additions.

### 16.1 Superuser accounts

```sql
SELECT rolname, rolcanlogin, rolvaliduntil FROM pg_roles WHERE rolsuper ORDER BY rolname;
```

### 16.2 Roles with elevated privileges (non-superusers)

```sql
SELECT rolname, rolcreatedb, rolcreaterole, rolreplication, rolbypassrls, rolcanlogin
FROM pg_roles
WHERE NOT rolsuper
  AND (rolcreatedb OR rolcreaterole OR rolreplication OR rolbypassrls)
ORDER BY rolname;
```

### 16.3 Schemas where PUBLIC can create objects

```sql
SELECT n.nspname AS schema_name, a.privilege_type
FROM pg_namespace n
CROSS JOIN LATERAL aclexplode(n.nspacl) a
WHERE a.grantee = 0                       -- 0 = PUBLIC
  AND a.privilege_type = 'CREATE'
  AND n.nspname NOT LIKE 'pg\_%'
  AND n.nspname <> 'information_schema';
```

Fix (PostgreSQL 15+ already denies this by default on new clusters) 🔴:

```sql
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

### 16.4 Tables accessible to PUBLIC

```sql
SELECT table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'PUBLIC'
  AND table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY table_schema, table_name;
```

### 16.5 Password policy: no expiry or already expired

```sql
SELECT rolname,
       rolvaliduntil,
       CASE WHEN rolvaliduntil IS NULL      THEN 'no expiry set'
            WHEN rolvaliduntil < now()      THEN 'EXPIRED'
            ELSE 'ok' END AS status
FROM pg_roles
WHERE rolcanlogin
ORDER BY status DESC, rolname;
```

Weak password hashes (superuser only):

```sql
SELECT rolname,
       CASE WHEN rolpassword LIKE 'md5%'          THEN 'md5 (weak, migrate to SCRAM)'
            WHEN rolpassword LIKE 'SCRAM-SHA-256%' THEN 'scram-sha-256'
            WHEN rolpassword IS NULL              THEN 'no password' END AS hash_type
FROM pg_authid
WHERE rolcanlogin;
```

### 16.6 Unused login roles

PostgreSQL does not store a "last login" time. Options:

- Turn on `log_connections = on` and report from the logs over a few months.
- As a rough, point-in-time hint, list login roles with no current session:

```sql
SELECT r.rolname
FROM pg_roles r
WHERE r.rolcanlogin
  AND NOT EXISTS (SELECT 1 FROM pg_stat_activity a WHERE a.usename = r.rolname)
ORDER BY r.rolname;
```

### 16.7 SSL / encryption status

```sql
SHOW ssl;

SELECT a.usename, a.client_addr, s.ssl, s.version, s.cipher
FROM pg_stat_activity a
JOIN pg_stat_ssl s ON s.pid = a.pid
WHERE a.backend_type = 'client backend'
ORDER BY s.ssl, a.usename;
```

Any row with `ssl = false` from a non-local `client_addr` is unencrypted traffic. Enforce SSL with `hostssl` lines in
`pg_hba.conf`:

```sql
SELECT line_number, type, database, user_name, address, auth_method
FROM pg_hba_file_rules
ORDER BY line_number;
```

---

## Quick threshold reference

| Check | Warning | Critical |
|---|---|---|
| XID age | 1 billion | 1.5 billion |
| Multixact age | 1 billion | 1.5 billion |
| Connection utilization | 70% | 95% |
| Idle in transaction | 5 min | 1 hour |
| Rollback rate | 5% | 20% |
| Dead tuples (table) | 20% | 30% |
| Dead tuples (database) | 10% | 20% |
| Cache hit ratio (OLTP) | < 99% | < 90% |
| Replication replay lag | 100 MB | 1 GB |
| Forced checkpoints | 5% | 20% |
| Stats modified since analyze | 10% | 20% |

## Related checklist for a healthy system

- Autovacuum on and running, no table near wraparound
- Connection utilization below 70%, no long `idle in transaction`
- No long blocking chains, no `AccessExclusiveLock` at peak
- `pg_stat_statements` enabled and reviewed weekly
- Cache hit ratio above 99% (OLTP)
- Replication lag near zero, no inactive slots, archiving error-free
- Mostly timed checkpoints
- Disk growth tracked, unused and duplicate indexes removed
