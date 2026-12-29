# Hide Passwords in PostgreSQL (psql) History

## 1. Recommended: use `\password`

Prompts for the password without displaying it, and sends it encrypted.

```
\password utiiap
```

## 2. Alternative: skip history with a leading space

```
\set HISTCONTROL ignorespace
 ALTER USER utiiap WITH PASSWORD 'NewPassword';
```

> **Note:** The line must start with a space. For multi-line statements, start every line with a space. This does not keep the statement out of server logs.

To make the setting permanent:

```bash
echo '\set HISTCONTROL ignorespace' >> ~/.psqlrc
```

## 3. Remove passwords already saved in history

Quit psql first:

```
\q
```

Delete matching lines:

```bash
sed -i '/with password/Id' ~/.psql_history
```

Reopen psql and verify:

```
\s
```

## 4. Check logging settings

```sql
SHOW log_statement;
SHOW pgaudit.log;
SHOW log_directory;
```

Search the server logs:

```bash
grep -ril "with password" /path/to/postgres/log/
```

## 5. Change the exposed password

```
\password utiiap
```

Update any application that connects as `utiiap`.
