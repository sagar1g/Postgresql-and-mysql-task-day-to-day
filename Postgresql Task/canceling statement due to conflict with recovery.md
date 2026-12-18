# Root Cause Analysis: "canceling statement due to conflict with recovery"

## 1. Summary

| Item | Details |
|---|---|
| Error | `ERROR: canceling statement due to conflict with recovery` |
| SQLSTATE | `40001` for most conflict types (`40P01` for deadlock conflicts) |
| Affected server | Read replica (hot standby) |
| Affected user | `reporting_user` |
| Affected function | `fn_get_client_details` (many calls failed within a few seconds) |
| Time of incident | Around 09:18 (confirm from logs) |
| Impact | Reporting queries cancelled and returned errors to the application |
| Severity | Medium (transient failures, no data loss) |

> **Note:** This error occurs only on a standby, never on the primary.

## 2. Architecture background

| Server | Role |
|---|---|
| Primary | Accepts writes. Source of WAL |
| Replica (hot standby) | Replays WAL from the primary and also serves read-only queries |

The replica does two jobs at once: replaying WAL and answering queries. Sometimes a WAL record cannot be replayed without breaking a query that is running right now.

Analogy: you are reading a page of a book and someone needs to tear that page out and replace it. The replica can either make replay wait, or cancel your query.

## 3. What happened

1. The primary changed data that a replica query still needed (cleanup, DDL, or a bulk change).
2. The change reached the replica as a WAL record.
3. Replay was blocked by running queries.
4. Replay waited up to `max_standby_streaming_delay` (default 30 seconds).
5. The queries were still blocking, so PostgreSQL cancelled them.
6. Many `fn_get_client_details` calls failed together, because they were caught in the same replay event.

`fn_get_client_details` is a fast function. It did not fail because it was slow. It failed because it touched objects involved in the conflicting WAL replay.

## 4. Root cause

**Direct cause:** WAL replay on the replica conflicted with running queries, and the conflict lasted longer than `max_standby_streaming_delay`, so PostgreSQL cancelled the queries.

**Likely underlying cause (confirm in section 6):** A change on the primary around 09:18 (bulk update or delete, vacuum cleanup, a materialized view refresh, or DDL) touched the same tables the reporting queries were reading.

### Conflict types

The `DETAIL:` line after the error shows which type occurred.

| Conflict type | Typical cause on primary | DETAIL message |
|---|---|---|
| Snapshot (most common) | VACUUM or HOT pruning removed old row versions the query still needed | "User query might have needed to see row versions that must be removed" |
| Lock | DDL (`ALTER TABLE`, `DROP`, `TRUNCATE`), VACUUM truncating the table tail, non-concurrent `REFRESH MATERIALIZED VIEW` | "User was holding a relation lock for too long" |
| Buffer pin | VACUUM needs a page the query has pinned | "User was holding shared buffer pin for too long" |
| Deadlock, tablespace, database dropped | Rare | Varies |

## 5. Contributing factors

| Factor | Why it contributes |
|---|---|
| `hot_standby_feedback = off` | The primary does not know about replica queries, so it vacuums rows they still need |
| `max_standby_streaming_delay` at default (30s) | Replay gives up on waiting quickly and cancels queries |
| Heavy writes, bulk jobs, or materialized view refresh during reporting hours | Creates conflicting WAL at busy times |
| Long-running reports on frequently updated tables | Longer queries are more likely to collide with replay |
| No retry logic in the application | A transient error becomes a user-visible failure |

## 6. Investigation steps

### 6.1 Find the conflict type (on the replica)

```sql
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin, confl_deadlock
FROM pg_stat_database_conflicts;
```

The column with the highest count shows the dominant conflict type.

### 6.2 Read the log

Look at the lines right after the error for the `DETAIL:` message and match it to the table in section 4.

```bash
grep -A 3 "conflict with recovery" /var/log/postgresql/postgresql-*.log
```

### 6.3 Check current settings (on the replica)

```sql
SHOW hot_standby_feedback;
SHOW max_standby_streaming_delay;
SHOW max_standby_archive_delay;
```

### 6.4 Check the primary around the incident time

- Bulk updates, deletes, or data loads
- `REFRESH MATERIALIZED VIEW` (check `platform_db.mv_*` views, which are strong suspects)
- DDL: `ALTER`, `DROP`, `TRUNCATE`
- Autovacuum on hot tables:

```sql
SELECT relname, last_autovacuum, last_autoanalyze, n_dead_tup
FROM pg_stat_user_tables
ORDER BY last_autovacuum DESC NULLS LAST
LIMIT 20;
```

## 7. Resolution

Apply these in order.

### 7.1 Enable hot standby feedback (replica)

```conf
hot_standby_feedback = on
```

The replica tells the primary which rows its oldest query still needs, so the primary does not vacuum them. This fixes most snapshot conflicts.

### 7.2 Increase the replay delay (replica)

```conf
max_standby_streaming_delay = 120s     # or -1 to wait forever on a reporting-only replica
```

### 7.3 Apply without a restart

```sql
SELECT pg_reload_conf();
```

### 7.4 Application change

Retry the query once or twice when it fails with SQLSTATE `40001`. Do this even after fixing the settings, since conflicts cannot be eliminated completely.

### 7.5 Primary changes

- Move bulk jobs, data loads, and refreshes away from reporting hours.
- Use `REFRESH MATERIALIZED VIEW CONCURRENTLY` (needs a unique index on the view).

## 8. Preventive actions

| Action | Where | Purpose |
|---|---|---|
| `vacuum_truncate = off` on affected tables (PG 12+) | Primary | Avoid lock conflicts from VACUUM truncating the table tail |
| `ALTER TABLE ... SET (vacuum_truncate = off);` | Primary | Per-table form of the above |
| Tune autovacuum on hot tables | Primary | Smaller, more frequent cleanups instead of large ones |
| `vacuum_defer_cleanup_age` | Primary | Older versions only. Removed in PG 16 |
| Index properly, avoid `SELECT *`, batch large reports | Application | Shorter queries collide less |
| Split workloads across replicas | Architecture | Long reports on one lenient replica, short latency-sensitive queries on another |
| Alert on `pg_stat_database_conflicts` growth | Monitoring | Detect the problem early |
| Alert on replica lag | Monitoring | Detect effects of longer replay delays |

### Split replica example

| Replica | Settings | Workload |
|---|---|---|
| Reporting replica | `hot_standby_feedback = on`, `max_standby_streaming_delay = -1` | Long reports and exports |
| Fast replica | `hot_standby_feedback = off`, `max_standby_streaming_delay = 30s` | Short, latency-sensitive queries |

## 9. Trade-offs

| Setting | Benefit | Cost |
|---|---|---|
| `hot_standby_feedback = on` | Far fewer cancelled queries | Primary may bloat if replica queries run for hours |
| Higher `max_standby_streaming_delay` | Queries get more time | Replica lag increases |
| `-1` (wait forever) | No cancellations from replay conflicts | Replica can fall far behind |

For a dedicated reporting replica, these trade-offs are normally acceptable.

## 10. Verification

After the changes, confirm:

```sql
-- On the replica: settings applied
SHOW hot_standby_feedback;
SHOW max_standby_streaming_delay;

-- Conflict counters should stop increasing
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin, confl_deadlock
FROM pg_stat_database_conflicts;
```

```sql
-- On the primary: replica is connected and feedback is reaching it
SELECT application_name, state, replay_lag
FROM pg_stat_replication;
```

- The error no longer appears in the log during reporting hours.
- Replica lag stays within your acceptable limit.
- No unusual growth in table size or dead tuples on the primary.

## 11. Quick reference

| Cause | Fix |
|---|---|
| Primary removes rows a replica query needs | `hot_standby_feedback = on` |
| Replica gives up too quickly | Increase `max_standby_streaming_delay` |
| Lock conflict from DDL or materialized view refresh | Reschedule, or use `REFRESH MATERIALIZED VIEW CONCURRENTLY` |
| VACUUM truncation lock conflict | `vacuum_truncate = off` |
| Long queries | Optimize, batch, or move to a dedicated replica |
| Transient error | Retry in the application |

## 12. Action items

| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Identify conflict type from `pg_stat_database_conflicts` and the log `DETAIL:` | DBA | |
| 2 | Enable `hot_standby_feedback` on the replica | DBA | |
| 3 | Raise `max_standby_streaming_delay` on the replica | DBA | |
| 4 | Find and reschedule the job running around 09:18 on the primary | DBA / App team | |
| 5 | Add retry logic for SQLSTATE `40001` | App team | |
| 6 | Add monitoring for conflicts and replica lag | DBA | |

## References

- Hot standby conflicts: https://www.postgresql.org/docs/current/hot-standby.html#HOT-STANDBY-CONFLICT
- Standby settings: https://www.postgresql.org/docs/current/runtime-config-replication.html#RUNTIME-CONFIG-REPLICATION-STANDBY
