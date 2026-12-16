# PostgreSQL: Create a User with SCRAM-SHA-256

## Overview

PostgreSQL has no `AUTH METHOD` option in `CREATE USER`. SCRAM-SHA-256 is controlled by two things:

| Setting | Purpose |
|---|---|
| `password_encryption` | Decides the hash format when a password is set |
| `pg_hba.conf` | Decides which login method is enforced |

Since PostgreSQL 14, `password_encryption` defaults to `scram-sha-256`.

## 1. Check the current setting

```sql
SHOW password_encryption;
```

Expected: `scram-sha-256`

To set it permanently, edit `postgresql.conf`:

```conf
password_encryption = scram-sha-256
```

Then reload:

```sql
SELECT pg_reload_conf();
```

## 2. Create the user

```sql
SET password_encryption = 'scram-sha-256';
CREATE USER appuser WITH LOGIN PASSWORD 'StrongPass';
```

To avoid typing the password in plain text (keeps it out of logs and history), use `psql`:

```
\password appuser
```

## 3. Verify the password hash

```sql
SELECT rolname, left(rolpassword, 14) AS hash_type
FROM pg_authid
WHERE rolname = 'appuser';
```

| Result | Meaning |
|---|---|
| `SCRAM-SHA-256$` | Correct |
| `md5...` | Old MD5 hash, reset the password |

## 4. Enforce SCRAM in `pg_hba.conf`

```conf
# TYPE  DATABASE  USER     ADDRESS        METHOD
host    all       appuser  0.0.0.0/0      scram-sha-256
```

Reload after editing:

```sql
SELECT pg_reload_conf();
```

## 5. Migrate existing MD5 users

Existing users stay on MD5 until their password is reset while `password_encryption = scram-sha-256`:

```sql
ALTER USER olduser WITH PASSWORD 'NewStrongPass';
```

> **Warning:** Reset all MD5 users **before** changing `pg_hba.conf` from `md5` to `scram-sha-256`. Otherwise those users cannot log in.

Find users still on MD5:

```sql
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';
```

## 6. Test the login

```bash
psql -h <host> -U appuser -d postgres
```

## Notes

- Run `pg_reload_conf()` after any `pg_hba.conf` change; no restart is needed.
- Client drivers must support SCRAM (libpq 10+, and recent JDBC/psycopg versions).
- Use a strong password and restrict the `ADDRESS` column to trusted networks instead of `0.0.0.0/0` where possible.
