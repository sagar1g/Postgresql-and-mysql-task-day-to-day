# Root Cause Analysis: Password Encryption (MD5)

## Issue

`md5` authentication was found during a compliance check. The recommended method is `scram-sha-256`.

## Findings

- `password_encryption` is already `scram-sha-256`.
- `pg_hba.conf` uses `md5`.
- MD5 passwords remain for `appadmin`, `msci`, `nagios_mk` and `sdd_uat`.

## Root cause (probable, to be confirmed)

The passwords were likely set while `password_encryption` was `md5`, or carried over from an older server. Existing hashes are not converted automatically.


## Current (md5):
- [ ] Does not meet the CIS recommendation.
- [ ] MD5 is weaker and is deprecated from PostgreSQL 18.
- [ ] Users with SCRAM passwords already authenticate using SCRAM, but users with MD5 passwords can still log in with MD5.

## After the change (scram-sha-256):

- [ ] Stronger password authentication that meets the recommendation.
- [ ] Users whose passwords are still stored as MD5 will not be able to log in until their passwords are reset.
- [ ] Applications with old drivers that do not support SCRAM will fail to connect.
- [ ] Existing sessions are not disconnected.
- [ ] No data or permissions are affected.


## Impact

Does not meet the CIS recommendation. Users with MD5 passwords will fail to log in if `pg_hba.conf` is changed before their passwords are reset.

## Solution

1. Confirm driver support for SCRAM.
2. Reset the passwords:

```sql
\password appadmin
\password msci
\password nagios_mk
\password sdd_uat
```

3. Verify (expected: 0 rows):

```sql
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';
```

4. Back up `pg_hba.conf`, change `md5` to `scram-sha-256`, then reload:

```sql
SELECT pg_reload_conf();
```

**query to see which user still use md5 auth_method**

```sql
SELECT rolname,
       CASE
           WHEN rolpassword LIKE 'md5%' THEN 'md5'
           WHEN rolpassword LIKE 'SCRAM-SHA-256$%' THEN 'scram-sha-256'
           ELSE 'no password'
       END AS password_type,
       rolvaliduntil
FROM pg_authid
WHERE rolcanlogin
ORDER BY password_type, rolname;
```
## Default password encryption

If `password_encryption` is not set, PostgreSQL uses the default for your version:

| PostgreSQL version | Default | New password stored as |
|---|---|---|
| 10 to 13 | `md5` | MD5 |
| 14 and later | `scram-sha-256` | SCRAM-SHA-256 |

On version 14 or later, new users use SCRAM by default. On version 13 or older, new users get an MD5 password unless you set the parameter first:

```sql
SET password_encryption = 'scram-sha-256';
CREATE USER new_user;
\password new_user
```

Check your server:

```sql
SELECT version();
SHOW password_encryption;
```

This server shows `scram-sha-256`, so new passwords will use it unless a session, role or database setting overrides it.


```

5. Test application logins.
