# PostgreSQL Timeout Settings

A simple guide to the timeout parameters.

## Quick comparison

| Setting | When the timer runs | What happens on timeout |
|---|---|---|
| `statement_timeout` | A query is running too long | Query is cancelled, connection stays open |
| `idle_in_transaction_session_timeout` | Transaction is open but doing nothing | Connection closed, transaction rolled back |
| `idle_session_timeout` (v14+) | Idle with no open transaction | Connection closed |

In `postgresql.conf`, `0` means disabled. A leading `#` means the line is commented out, so the default applies.

```conf
#idle_in_transaction_session_timeout = 0   # in milliseconds, 0 is disabled
#idle_session_timeout = 0                  # in milliseconds, 0 is disabled
#statement_timeout = 0
```

## 1. statement_timeout

The server is still working on your query. Time spent waiting for a lock counts too.

```sql
SET statement_timeout = '5s';
SELECT pg_sleep(10);
-- ERROR: canceling statement due to statement timeout
```

If this happens inside a transaction, you must `ROLLBACK`.

## 2. idle_in_transaction_session_timeout

You started a transaction and went silent. Locks stay held, and vacuum cleanup can be blocked.

```sql
BEGIN;
UPDATE accounts SET balance = 100 WHERE id = 1;  -- row is now locked
-- no COMMIT or ROLLBACK
```

## 3. idle_session_timeout

Connected but doing nothing. The connection still uses memory and a `max_connections` slot. Be careful with connection pools, which keep idle connections on purpose.

## Which parameter for which state?

| `state` in `pg_stat_activity` | Parameter |
|---|---|
| `idle` | `idle_session_timeout` |
| `idle in transaction` | `idle_in_transaction_session_timeout` |
| `idle in transaction (aborted)` | `idle_in_transaction_session_timeout` |

## How to set

```sql
-- Current session only
SET statement_timeout = '30s';

-- One role (applies to new connections)
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user SET idle_session_timeout = '10min';

-- Whole server
ALTER SYSTEM SET idle_in_transaction_session_timeout = '5min';
SELECT pg_reload_conf();
```

A number without a unit means milliseconds, so `5000` is 5 seconds.

## Suggested starting values

Adjust these for your application.

```conf
statement_timeout = '30s'                   # better set per role if you run long jobs
idle_in_transaction_session_timeout = '5min'
idle_session_timeout = 0                    # leave off server-wide with pools
```

## Find idle sessions

```sql
SELECT pid,
       usename,
       state,
       now() - state_change AS idle_for,
       query                              -- last query that ran
FROM pg_stat_activity
WHERE state LIKE 'idle%'
ORDER BY idle_for DESC;
```

| State you see | Parameter to set |
|---|---|
| `idle` | `idle_session_timeout` |
| `idle in transaction` | `idle_in_transaction_session_timeout` |
| `idle in transaction (aborted)` | `idle_in_transaction_session_timeout` |

## PostgreSQL 17+

`transaction_timeout` limits the total length of a transaction, whether it is busy or idle.

```sql
SET transaction_timeout = '10min';
```

## When to set `statement_timeout`

Set `statement_timeout` when you don't want any query to run longer than a certain time.

| Situation | Suggested value |
|---|---|
| Web app or API user (users are waiting) | `5s` to `30s` |
| Manual queries on production | `1min` |
| Reporting or analytics user | `5min` to `30min` |
| Backups, migrations, index creation | `0` (disabled) |

These are starting points, so check how long your normal queries take first.

```sql
-- application user
ALTER ROLE app_user SET statement_timeout = '30s';

-- reporting user
ALTER ROLE report_user SET statement_timeout = '10min';

-- before a long migration, in that session only
SET statement_timeout = 0;
```

Avoid setting it server-wide in `postgresql.conf`, because it can also cancel long maintenance jobs.
