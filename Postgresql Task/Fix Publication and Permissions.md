# Datastream Heiq-to-bq: Fix Publication and Permissions

- **Database:** `heiq_prod_db`
- **Stream:** `Heiq-to-bq`
- **Publication:** `datastream_pub`
- **Datastream user:** `datastream_user`

Run all SQL as `postgres`: `sudo -u postgres psql -d heiq_prod_db`

---

## Tasks

### 1. Check what is in the publication

- [ ] Check publications and the tables in `datastream_pub`

```sql
SELECT pubname, puballtables FROM pg_publication;
SELECT schemaname, tablename FROM pg_publication_tables WHERE pubname = 'datastream_pub' ORDER BY 1,2;
```

### 2. Find tables NOT in the publication

- [ ] Run the query and save the output
- [ ] Compare the output with the stream's include list in the Datastream console

```sql
SELECT t.schemaname, t.tablename
FROM pg_tables t
LEFT JOIN pg_publication_tables p
  ON p.schemaname = t.schemaname AND p.tablename = t.tablename AND p.pubname = 'datastream_pub'
WHERE t.schemaname IN ('application','public') AND p.tablename IS NULL
ORDER BY 1,2;
```

## To see which table is not include in publication:-

```sql
SELECT t.schemaname, t.tablename
FROM pg_tables t
LEFT JOIN pg_publication_tables p
  ON p.schemaname = t.schemaname AND p.tablename = t.tablename AND p.pubname = 'datastream_pub'
WHERE t.schemaname IN ('application','public') AND p.tablename IS NULL
ORDER BY 1,2;
```

## Included or not included :- 

```sql
SELECT t.schemaname,
       t.tablename,
       CASE WHEN p.tablename IS NOT NULL THEN 'INCLUDED' ELSE 'NOT INCLUDED' END AS publication_status
FROM pg_tables t
LEFT JOIN pg_publication_tables p
  ON  p.pubname    = 'datastream_pub'
  AND p.schemaname = t.schemaname
  AND p.tablename  = t.tablename
WHERE t.schemaname IN ('application','public')
ORDER BY publication_status, t.schemaname, t.tablename;
```



> [!IMPORTANT]
> Any table that is in the include list but shows up in this result must be fixed before resuming the stream.

### 3. Check that `datastream_user` can read the schema and tables

- [ ] Run the permission checks
- [ ] If any rows are returned or `usage_ok` is `f`, apply the grants

```sql
SELECT nspname, has_schema_privilege('datastream_user', nspname, 'USAGE') AS usage_ok
FROM pg_namespace WHERE nspname IN ('application','public');

SELECT schemaname, tablename
FROM pg_tables
WHERE schemaname IN ('application','public')
  AND NOT has_table_privilege('datastream_user', quote_ident(schemaname)||'.'||quote_ident(tablename), 'SELECT');
```

Fix:

```sql
GRANT USAGE ON SCHEMA application TO datastream_user;
GRANT SELECT ON ALL TABLES IN SCHEMA application TO datastream_user;
ALTER DEFAULT PRIVILEGES FOR ROLE heiq_owner IN SCHEMA application GRANT SELECT ON TABLES TO datastream_user;
```

> [!NOTE]
> The default-privileges line uses `FOR ROLE heiq_owner` because `heiq_owner` owns the schema and most likely creates new tables. Without it, tables created later are not readable by `datastream_user`.

### 4. Add the missing tables to the publication

- [ ] Check the PostgreSQL version: `SELECT version();`
- [ ] Add the missing tables

```sql
ALTER PUBLICATION datastream_pub ADD TABLE application.<table1>, application.<table2>;
```

PostgreSQL 15 or later, to cover the whole schema and all tables:

```sql
ALTER PUBLICATION datastream_pub ADD TABLES IN SCHEMA application;
```

- [ ] Verify the publication table count

```sql
SELECT pubname, count(*) FROM pg_publication_tables GROUP BY pubname;
```

### 5. Check replica identity (tables without a primary key)

- [ ] Run the check
- [ ] Set `REPLICA IDENTITY FULL` on any table returned

```sql
SELECT c.relname
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'application' AND c.relkind = 'r' AND c.relreplident = 'd'
  AND NOT EXISTS (SELECT 1 FROM pg_index i WHERE i.indrelid = c.oid AND i.indisprimary);
```

```sql
ALTER TABLE application.<table_name> REPLICA IDENTITY FULL;
```

### 6. Confirm the replication slot is healthy

- [ ] `wal_level` is `logical`
- [ ] `wal_status` is not `lost`

```sql
SELECT slot_name, active, wal_status FROM pg_replication_slots;
SHOW wal_level;
```

### 7. Resume the stream

- [ ] Remove from the include list any table that no longer exists in the database
- [ ] Click **Start/Resume** in Datastream: Streams, then `Heiq-to-bq`
- [ ] Confirm the slot is `active = t` and the lag is shrinking

```sql
SELECT slot_name, active, wal_status,
       round(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)/1024/1024, 2) AS lag_mb
FROM pg_replication_slots;
```

### 8. After resume

- [ ] Trigger a backfill for newly added tables if it does not start automatically
- [ ] Compare row counts between PostgreSQL and BigQuery

---

## Done when

- [ ] All include-list tables are in `datastream_pub`
- [ ] `datastream_user` has SELECT on all of them
- [ ] Stream status is **Running**
- [ ] Slot lag is back to normal

## NOTE:-

## Check the slot, then resume

```sql
SELECT slot_name, active, wal_status FROM pg_replication_slots;
SHOW wal_level;
```

## How the status is decided
| wal_status | Meaning | Action |
|---|---|---|
| `reserved` | Retained WAL is within `max_wal_size` (normal) | None |
| `extended` | Retained WAL is beyond `max_wal_size`, but still protected by the slot | Resume the stream, check disk space |
| `unreserved` | The slot is about to lose WAL at the next checkpoint | Urgent: resume the stream or free up space immediately |
| `lost` | WAL was removed, so the slot is unusable | Recreate the slot and run a backfill |


## Why "extended" matters

extended means the slot is holding back more WAL than max_wal_size. 
While the stream was down, WAL has been piling up on the server. Check how much, and that the disk has room:

