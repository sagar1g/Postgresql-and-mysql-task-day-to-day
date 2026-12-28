# PostgreSQL `passwordcheck`

A bundled PostgreSQL contrib module that rejects weak passwords at the moment they are set.

## Table of Contents

- [Overview](#overview)
- [Default Rules](#default-rules)
- [Installation and Setup](#installation-and-setup)
- [Verification](#verification)
- [Configuration](#configuration)
- [Behavior with Existing Users](#behavior-with-existing-users)
- [Limitations](#limitations)
- [Alternatives](#alternatives)
- [Troubleshooting](#troubleshooting)

## Overview

`passwordcheck` hooks into password changes and validates the new password before it is stored. The check runs on any of these:

- `CREATE ROLE ... PASSWORD '...'`
- `ALTER ROLE ... PASSWORD '...'`
- `\password` in `psql`

If the password fails a check, the command errors out and the password is **not** set.

## Default Rules

| Rule | Description |
|------|-------------|
| Minimum length | At least 8 characters |
| No username | Password must not contain the role name |
| Mixed characters | Must contain both letters and non-letters (digits or punctuation) |
| Dictionary check | Only if PostgreSQL was compiled with CrackLib |

## Installation and Setup

> The module ships with PostgreSQL. On some Linux distributions it is part of the `postgresql-contrib` package.

**1. Locate your config file**

```sql
SHOW config_file;
```

**2. Edit `postgresql.conf`**

```conf
shared_preload_libraries = 'passwordcheck'
```

If other libraries are already listed, append to the list:

```conf
shared_preload_libraries = 'pg_stat_statements,passwordcheck'
```

**3. Restart PostgreSQL** (a reload is not enough)

```bash
sudo systemctl restart postgresql
```

The service name may differ, for example `postgresql-16`.

## NOTE

> No `CREATE EXTENSION` is required.

> You can't see passwordcheck in the extension list, because it is not an extension. That is why your query returned 0 rows. It is a loadable library with no CREATE EXTENSION step, so it will never appear in pg_extension or pg_available_extensions.

## Verification

```sql
SHOW shared_preload_libraries;
```

Test that weak passwords are rejected:

```sql
CREATE ROLE test_user LOGIN PASSWORD 'short';
-- ERROR:  password is too short

CREATE ROLE test_user LOGIN PASSWORD 'alllettersonly';
-- ERROR:  password must contain both letters and nonletters
```

Test that a valid password is accepted:

```sql
CREATE ROLE test_user LOGIN PASSWORD 'Str0ng#Pass2026';
-- CREATE ROLE

DROP ROLE test_user;
```

## Configuration

| PostgreSQL version | Configurable? |
|--------------------|---------------|
| 17 and older | No. Rules are hardcoded. Changing them requires editing the source and recompiling. |
| 18 and newer | Minimum length can be set with `passwordcheck.min_password_length`. |

Example (PostgreSQL 18+):

```conf
shared_preload_libraries = 'passwordcheck'
passwordcheck.min_password_length = 12
```

Restart PostgreSQL after changing it. Confirm the exact parameter name in the documentation for your version.

## To check which parameter we need to set config file

```sql
SELECT name, setting, unit FROM pg_settings WHERE name LIKE 'passwordcheck.%';
```

## Behavior with Existing Users

Enabling `passwordcheck` does **not** affect existing roles:

- Existing passwords stay valid and users can keep logging in.
- The check runs only when a password is created or changed.
- Stored passwords are hashes, so the module cannot inspect them.

To force existing users onto the new rules, make them change passwords, for example by expiring the old ones:

```sql
ALTER ROLE some_user VALID UNTIL '2026-12-31';
```

## Limitations

- No required uppercase, digit, or special-character rules.
- No password history or reuse prevention.
- No expiry or rotation (use `VALID UNTIL`).
- No lockout after failed logins.
- **Pre-hashed passwords bypass the check.** If a client supplies a value such as `SCRAM-SHA-256$...`, the module cannot see the plaintext.
- Treat it as a baseline guardrail, not a strong security control.

## Alternatives

| Option | Use when |
|--------|----------|
| [`credcheck`](https://github.com/HexaCluster/credcheck) | You need configurable length, character classes, history, expiry, and lockout |
| LDAP / Active Directory | Your organization already enforces a password policy |
| Kerberos / GSSAPI | You want single sign-on |
| PAM | You want OS-level policy |
| Certificate authentication | You want passwordless access |
| OAuth (PostgreSQL 18+) | You use an identity provider |

Example `credcheck` configuration:

```conf
shared_preload_libraries = 'credcheck'

credcheck.password_min_length = 12
credcheck.password_min_upper = 1
credcheck.password_min_lower = 1
credcheck.password_min_digit = 1
credcheck.password_min_special = 1
credcheck.password_contain_username = on
credcheck.password_reuse_history = 5
credcheck.password_valid_until = 90
credcheck.max_auth_failure = 5
```

Parameter names can vary by version; check the credcheck README.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Weak passwords still accepted | Confirm `SHOW shared_preload_libraries;` lists `passwordcheck` and that you **restarted** PostgreSQL |
| Server fails to start | Verify the module is installed (install `postgresql-contrib` if needed) and the name is spelled correctly |
| Check seems skipped | The password may have been supplied pre-hashed |
| Using a managed service (RDS, Azure, Cloud SQL) | Custom preloaded libraries are generally not allowed; use the provider's IAM or identity integration |

## References

- [PostgreSQL docs: passwordcheck](https://www.postgresql.org/docs/current/passwordcheck.html)
