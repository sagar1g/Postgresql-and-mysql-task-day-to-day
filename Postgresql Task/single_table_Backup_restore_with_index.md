# PostgreSQL: Copy `health.ucg_grid` from `commpro_dev_new` to QA

Replace the `<...>` placeholders before running the commands.

## Step 0: Check Dependencies (QA)

```bash
psql -h <qa_host> -p 5432 -U <user> -d <qa_db> -c "\d+ health.ucg_grid"
```

Note any views, or foreign keys under **Referenced by**. These will keep pointing to the renamed backup table, so recreate them after the restore.

## Step 1: Rename the Existing Table (QA)

Connect to the QA database:

```bash
psql -h <qa_host> -p 5432 -U <user> -d <qa_db>
```

Then run:

```sql
BEGIN;

ALTER TABLE health.ucg_grid RENAME TO ucg_grid_bak3112;

DO $$
DECLARE r record;
BEGIN
  -- Indexes (this also renames PK and unique constraints)
  FOR r IN
    SELECT c.relname
    FROM pg_index i
    JOIN pg_class c ON c.oid = i.indexrelid
    WHERE i.indrelid = 'health.ucg_grid_bak3112'::regclass
  LOOP
    EXECUTE format('ALTER INDEX health.%I RENAME TO %I',
                   r.relname, left(r.relname, 55) || '_bak3112');
  END LOOP;

  -- Sequences owned by the table (serial or identity columns)
  FOR r IN
    SELECT s.relname
    FROM pg_depend d
    JOIN pg_class s ON s.oid = d.objid AND s.relkind = 'S'
    WHERE d.refobjid = 'health.ucg_grid_bak3112'::regclass
      AND d.deptype IN ('a', 'i')
  LOOP
    EXECUTE format('ALTER SEQUENCE health.%I RENAME TO %I',
                   r.relname, left(r.relname, 55) || '_bak3112');
  END LOOP;
END $$;

COMMIT;
```
> [!NOTE]
> Step 1 renames the old `ucg_grid` table, along with its indexes and owned sequences, by adding `_bak3112`.
> This frees the original names for the restore. No data is copied or deleted.


## Step 2: Back Up the Table (`commpro_dev_new`)

Run from the OS shell, not inside `psql`:

```bash
pg_dump -h <dev_host> -p 5432 -U <user> -d commpro_dev_new \
  -t health.ucg_grid -Fc -v -f ucg_grid_3112.dump
```

## Step 3: Restore into QA

```bash
pg_restore -h <qa_host> -p 5432 -U <user> -d <qa_db> \
  --single-transaction --no-owner --no-privileges -v ucg_grid_3112.dump
```

- `--single-transaction` rolls back the whole restore if anything fails.
- `--no-owner --no-privileges` avoids errors from roles that don't exist in QA.

Re-apply the required grants afterwards. Check the old ones in `psql`:

```sql
\dp health.ucg_grid_bak3112
```

## Step 4: Verify

### Row Count

Run in both `commpro_dev_new` and QA. The counts should match.

```sql
SELECT count(*) FROM health.ucg_grid;
```

### Table Structure

Run in QA:

```sql
\d+ health.ucg_grid
```

### Indexes

Run in both databases and compare the results:

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'health'
  AND tablename = 'ucg_grid';
```
