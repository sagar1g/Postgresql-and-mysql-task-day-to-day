# PostgreSQL: `log_min_duration_statement` (Slow Query Logging)

## Overview

`log_min_duration_statement` logs any statement that runs **longer than the time you set**, along with how long it took. It is the main setting for finding slow queries.

| Value | Meaning |
|---|---|
| `-1` | Off (default) |
| `0` | Log every statement with its duration |
| `500` or `500ms` | Log statements taking 500 ms or more |
| `3s` or `3000` | Log statements taking 3 seconds or more |

> **Note:** A number with no unit is read as milliseconds. Only statements at or above the threshold are logged; faster ones are not written.

## 1. Configure

Edit `postgresql.conf`:

```conf
log_min_duration_statement = 3s
log_line_prefix = '%t [%p-%l]: user=%u,db=%d,app=%a,client=%h '    
```

Apply with a reload (no restart needed):

```sql
SELECT pg_reload_conf();
```

Confirm:

```sql
SHOW log_min_duration_statement;
```

### Per database or role

```sql
ALTER DATABASE mydb SET log_min_duration_statement = '1s';
ALTER ROLE report_user SET log_min_duration_statement = '10s';
```

## 2. Example

With the setting at `3s`:

```sql
SELECT 1;                  -- fast, not logged
SELECT pg_sleep(1);        -- 1 second, not logged
SELECT pg_sleep(4);        -- 4 seconds, logged
```

Log output:

```
2026-12-18 10:15:42.123 IST [2481] postgres@mydb LOG:  duration: 4003.512 ms  statement: SELECT pg_sleep(4);
```

### How to read the line

| Part | Meaning |
|---|---|
| `2026-12-18 10:15:42.123 IST` | Time the line was written (`%m`) |
| `[2481]` | Process ID (`%p`) |
| `postgres@mydb` | User and database (`%u@%d`) |
| `duration: 4003.512 ms` | Time the query took |
| `statement: ...` | The SQL that ran |

> **Note:** PostgreSQL does not add a "slow query" label. Any line containing `duration:` is one that crossed your threshold.

## 3. Find the log file

```sql
SHOW log_directory;
SHOW log_filename;
SHOW data_directory;
SELECT pg_current_logfile();    -- PG 10+, when logging_collector is on
```

Typical locations:

| OS | Path |
|---|---|
| Debian/Ubuntu | `/var/log/postgresql/` |
| RHEL/CentOS | `$PGDATA/log/` |

## 4. Check slow queries in the log

Search for slow queries:

```bash
grep "duration:" /var/log/postgresql/postgresql-*.log
```

Watch live:

```bash
tail -f /var/log/postgresql/postgresql-16-main.log | grep --line-buffered "duration:"
```

Only queries taking 10 seconds or more:

```bash
grep -E "duration: [0-9]{5,}\.[0-9]+ ms" /var/log/postgresql/postgresql-*.log
```

Top 10 slowest:

```bash
grep -o "duration: [0-9.]* ms.*" /var/log/postgresql/postgresql-*.log \
  | sort -t' ' -k2 -nr | head -10
```

Count slow queries:

```bash
grep -c "duration:" /var/log/postgresql/postgresql-*.log
```

## 5. Interaction with `log_statement = 'all'`

If both are on, the query is logged twice, and the slow line may show only the duration:

```
LOG:  statement: SELECT * FROM orders WHERE status = 'open';
LOG:  duration: 3012.345 ms
```

Match the two lines using the same `[pid]` in `log_line_prefix`.

If you only care about slow queries, set `log_statement = 'none'`. Each slow query then appears once with its text:

```
LOG:  duration: 3012.345 ms  statement: SELECT * FROM orders WHERE status = 'open';
```

## 6. Store slow queries in a separate file (optional)

When logging through syslog, add this rule to `/etc/rsyslog.d/10-postgres.conf`, **before** the general `postgres.log` rule and after the `AUDIT:` rule:

```conf
if $programname == 'postgres' and $msg contains 'duration:' then {
    action(type="omfile" file="/var/log/postgresql/slow.log"
           fileOwner="postgres" fileGroup="adm" fileCreateMode="0640")
    stop
}
```

Validate and restart:

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
```

## 7. Related settings

| Parameter | Purpose |
|---|---|
| `log_min_duration_sample` | Log only a sample of statements above a threshold (PG 13+) |
| `log_statement_sample_rate` | Fraction of statements to sample, e.g. `0.1` for 10% |
| `log_duration` | Log the duration of every statement (very noisy) |
| `auto_explain` | Extension that logs the execution plan of slow queries |
| `pg_stat_statements` | Extension that tracks cumulative timing per query without log parsing |

## Notes

- It measures total execution time, including time spent waiting on locks.
- Setting it to `0` logs everything and can quickly fill the disk. Use it only briefly.
- Slow statements that fail still appear in the log with their duration.
- For reports from these log lines, use `pgBadger`.

## References

- PostgreSQL docs: https://www.postgresql.org/docs/current/runtime-config-logging.html
- pgBadger: https://github.com/darold/pgbadger
