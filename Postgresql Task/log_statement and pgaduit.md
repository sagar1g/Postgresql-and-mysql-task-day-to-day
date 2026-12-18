# PostgreSQL: `log_statement` vs `pgaudit`

## Overview

PostgreSQL has two ways to record SQL activity. They are controlled by different settings and serve different purposes.

## Main Difference:- 

**log_statement** is like a diary of SQL text. It writes down "someone ran this query." That's all.

**pgaudit.log** is like a security camera report. It writes down who did what, what type of action it was, and which table was touched, in a fixed format that's easy to search and prove to an auditor.



| Component | Purpose |
|---|---|
| `log_statement` | Built-in. Logs the SQL text of statements |
| `pgaudit` | Extension. Logs structured audit entries (who, what class, which object) |

## 1. Main difference in simple words

- **`log_statement`** is a **diary of SQL text**. It notes "someone ran this query" and nothing more.
- **`pgaudit`** is a **security camera report**. It notes what type of action ran (read, write, DDL) and which table it touched, in a fixed format that auditors can search.

| | `log_statement` | `pgaudit` |
|---|---|---|
| Comes from | Built into PostgreSQL | Extension you install |
| Log line starts with | `statement:` | `AUDIT:` |
| Records | Query text only | Query text, class, command, object name |
| Choose what to log | 4 levels: none, ddl, mod, all | Pick classes: read, write, ddl, role, function, misc |
| Object info (table name) | No | Yes |
| Statements inside functions | Not shown separately | Shown as nested statements |
| Best for | Debugging, seeing running queries | Security and compliance audits |

### Example

Statement run:

```sql
UPDATE salary SET amount = 5000 WHERE id = 1;
```

`log_statement = 'all'` writes:

```
LOG:  statement: UPDATE salary SET amount = 5000 WHERE id = 1;
```

`pgaudit.log = 'write'` writes:

```
LOG:  AUDIT: SESSION,1,1,WRITE,UPDATE,TABLE,public.salary,UPDATE salary SET amount = 5000 WHERE id = 1;,<none>
```

Audit line fields: `AUDIT_TYPE, STATEMENT_ID, SUBSTATEMENT_ID, CLASS, COMMAND, OBJECT_TYPE, OBJECT_NAME, STATEMENT, PARAMETER`.

## 2. `log_statement` parameter

| Value | What gets logged |
|---|---|
| `none` | Nothing (default) |
| `ddl` | CREATE, ALTER, DROP |
| `mod` | `ddl` plus INSERT, UPDATE, DELETE, TRUNCATE, COPY FROM |
| `all` | Every statement, including SELECT and SET |

> **Notes**
> - Only one value can be set. Each level includes the one before it.
> - Statements that fail to parse are not logged. Use `log_min_error_statement = error` to catch those.
> - Only superusers can change it with `SET`, so normal users cannot turn it off.

### Related settings

| Parameter | Meaning |
|---|---|
| `log_line_prefix` | Text added before each line, e.g. `'%t [%p-%l]: user=%u,db=%d,app=%a,client=%h '` = time, pid, user@db, client host |
| `log_min_duration_statement` | `-1` off, `0` log every statement with duration, `500` only statements slower than 500 ms |
| `log_connections` | Log each login |
| `log_disconnections` | Log each logout |

## 3. `pgaudit.log` classes

| Class | Covers |
|---|---|
| `read` | SELECT, COPY from a table or query |
| `write` | INSERT, UPDATE, DELETE, TRUNCATE, COPY to a table |
| `function` | Function calls and DO blocks |
| `role` | GRANT, REVOKE, CREATE/ALTER/DROP ROLE |
| `ddl` | All DDL not covered by `role` |
| `misc` | DISCARD, FETCH, CHECKPOINT, VACUUM, SET |
| `misc_set` | SET commands only |
| `all` | Everything above |

Combine classes with commas, or remove one with a minus:

```conf
pgaudit.log = 'read, write, ddl, role'
pgaudit.log = 'all, -misc'
```

## 4. Other pgaudit parameters

| Parameter | Default | Meaning |
|---|---|---|
| `pgaudit.log_level` | `log` | Severity of audit lines. Keep `log` so they do not go to clients |
| `pgaudit.log_parameter` | off | Include bind parameter values |
| `pgaudit.log_relation` | off | One line per table touched by a statement |
| `pgaudit.log_catalog` | on | Log statements touching only `pg_catalog`. Set off to cut noise |
| `pgaudit.log_statement` | on | Include the statement text |
| `pgaudit.log_statement_once` | off | Log statement text only on the first entry of a statement |
| `pgaudit.log_client` | off | Also send audit messages to the client. Leave off in production |
| `pgaudit.log_rows` | off | Include rows affected (pgaudit 1.7+) |
| `pgaudit.log_nested_statements` | on | Log statements run inside functions and DO blocks |
| `pgaudit.role` | empty | Master role used for object-level auditing |

## 5. Configuration

### 5.1 Install pgaudit

Debian/Ubuntu (replace `16` with your version):

```bash
sudo apt-get install -y postgresql-16-pgaudit
```

RHEL/CentOS (package name depends on your repo):

```bash
sudo dnf install -y pgaudit_16
```

### 5.2 Edit `postgresql.conf`

```conf
shared_preload_libraries = 'pgaudit'

# Normal logging
log_statement = 'all'
log_line_prefix = '%m [%p] %u@%d %h '
log_connections = on
log_disconnections = on

# pgaudit
pgaudit.log = 'write, ddl, role'
pgaudit.log_level = log
pgaudit.log_catalog = off
pgaudit.log_parameter = on
pgaudit.log_relation = on
```

### 5.3 Apply

```bash
sudo systemctl restart postgresql
```

> **Note:** `shared_preload_libraries` needs a full restart, not just a reload.

Create the extension in every database you want audited:

```sql
CREATE EXTENSION IF NOT EXISTS pgaudit;
```

The `pgaudit.*` settings can later be changed with a reload (no restart):

```sql
SELECT pg_reload_conf();
```

### 5.4 Per-role and per-database auditing

```sql
ALTER ROLE app_user SET pgaudit.log = 'read, write';
ALTER DATABASE hr SET pgaudit.log = 'all';
```

### 5.5 Object auditing (specific tables only)

```sql
CREATE ROLE auditor NOLOGIN;
ALTER SYSTEM SET pgaudit.role = 'auditor';
SELECT pg_reload_conf();

GRANT SELECT, UPDATE ON public.salaries TO auditor;
```

Every SELECT or UPDATE on `public.salaries` is now audited, whoever runs it.

## 6. Verify

```sql
CREATE TABLE audit_test(id int);
INSERT INTO audit_test VALUES (1);
```

Check your PostgreSQL log. Expected output:

```
LOG:  statement: INSERT INTO audit_test VALUES (1);
LOG:  AUDIT: SESSION,1,1,WRITE,INSERT,TABLE,public.audit_test,INSERT INTO audit_test VALUES (1);,<none>
```

## 7. Which one to use

| Goal | Recommended setting |
|---|---|
| Troubleshooting | `log_statement = 'mod'` or `'all'`, plus `log_min_duration_statement` |
| Compliance | `pgaudit.log = 'write, ddl, role'` with `pgaudit.log_parameter = on` |
| Audit reads on sensitive tables | Object auditing with `pgaudit.role` |
| Both on, logs split | Keep both, split by the `AUDIT:` prefix (see the separate-log guide) |
| Both on, logs not split | Set `log_statement = 'none'` to avoid duplicates |

## Notes

- With `log_statement = 'all'` and `pgaudit.log` both on, each statement is logged twice: once as `statement:` and once as `AUDIT:`.
- `pgaudit.log = 'read'` on everything is very noisy. Prefer object auditing for sensitive tables.
- pgaudit has no log file of its own. It writes through the normal PostgreSQL log. To store it separately, route logs through syslog and split on `AUDIT:`.

## References

- pgaudit: https://github.com/pgaudit/pgaudit
- pgauditlogtofile: https://github.com/fmbiete/pgauditlogtofile
