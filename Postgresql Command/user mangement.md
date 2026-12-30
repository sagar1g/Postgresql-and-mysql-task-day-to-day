# PostgreSQL Permissions and Ownership Guide

## Table of Contents

1. [Grant SELECT on a Single Table](#1-grant-select-on-a-single-table)
2. [Grant Read-Only on All Schemas and Tables](#2-grant-read-only-on-all-schemas-and-tables)
3. [Grant SELECT to Multiple Users](#3-grant-select-to-multiple-users)
4. [Grant SELECT on Multiple Schemas](#4-grant-select-on-multiple-schemas)
5. [Grant Read and Write on All Schemas and Tables](#5-grant-read-and-write-on-all-schemas-and-tables)
6. [Change Owner](#6-change-owner)
7. [Get the Exact Row Count of Every Table](#7-get-the-exact-row-count-of-every-table)
8. [Audit a User's Privileges](#8-audit-a-users-privileges)

---

## 1. Grant SELECT on a Single Table

### Grant

```sql
GRANT SELECT ON TABLE master.vw_segment_product_mapping TO cmotsread;
```

### Check: multiple tables

```sql
SELECT 'cmotsread' AS username,
       t.tbl AS table_name,
       has_table_privilege('cmotsread', t.tbl, 'SELECT') AS can_select
FROM (VALUES
  ('master.segment_product'),
  ('master.segment_clienttype'),
  ('master.product'),
  ('master.category'),
  ('master.entity_subtype')
) AS t(tbl);
```

### Check: single view

```sql
SELECT 'cmotsread' AS username,
       t.tbl AS table_name,
       has_table_privilege('cmotsread', t.tbl, 'SELECT') AS can_select
FROM (VALUES
  ('master.vw_segment_product_mapping')
) AS t(tbl);
```

### Check: schema usage and table access

```sql
SELECT 'appbadlav' AS username,
       t.tbl      AS table_name,
       has_schema_privilege('appbadlav', split_part(t.tbl, '.', 1), 'USAGE') AS schema_usage,
       has_table_privilege('appbadlav', t.tbl, 'SELECT')                     AS can_select,
       has_schema_privilege('appbadlav', split_part(t.tbl, '.', 1), 'USAGE')
         AND has_table_privilege('appbadlav', t.tbl, 'SELECT')               AS can_actually_read
FROM (VALUES
  ('transactions.vw_mf_tr_entries_detail')
) AS t(tbl)
```

---

## 2. Grant Read-Only on All Schemas and Tables

### Grant

```sql
DO $$
DECLARE
    s RECORD;
BEGIN
    FOR s IN
        SELECT schema_name
        FROM information_schema.schemata
        WHERE schema_name NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
          AND schema_name NOT LIKE 'pg_temp%'
          AND schema_name NOT LIKE 'pg_toast_temp%'
    LOOP
        EXECUTE format('GRANT USAGE ON SCHEMA %I TO ibeatsreaduser', s.schema_name);
        EXECUTE format('GRANT SELECT ON ALL TABLES IN SCHEMA %I TO ibeatsreaduser', s.schema_name);
        EXECUTE format('GRANT SELECT ON ALL SEQUENCES IN SCHEMA %I TO ibeatsreaduser', s.schema_name);
    END LOOP;
END $$;
```

### Check

```sql
SELECT u.usename,
       s.schema_name,
       has_schema_privilege(u.usename, s.schema_name, 'USAGE') AS schema_usage_granted,
       COUNT(t.table_name) FILTER (
           WHERE NOT has_table_privilege(u.usename,
                     format('%I.%I', t.table_schema, t.table_name), 'SELECT')
       ) AS tables_without_select
FROM (VALUES ('appbadlav')) AS u(usename)
CROSS JOIN (VALUES ('transactions')) AS s(schema_name)
LEFT JOIN information_schema.tables t
       ON t.table_schema = s.schema_name
GROUP BY u.usename, s.schema_name;
```

---

## 3. Grant SELECT to Multiple Users

### Grant

```sql
DO $$
DECLARE
    s RECORD;
    u TEXT;
BEGIN
    FOREACH u IN ARRAY ARRAY['Arunchaube', 'Vikaspal', 'DeepaliChaudhari']
    LOOP
        FOR s IN
            SELECT schema_name
            FROM information_schema.schemata
            WHERE schema_name NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
              AND schema_name NOT LIKE 'pg_temp%'
              AND schema_name NOT LIKE 'pg_toast_temp%'
        LOOP
            EXECUTE format('GRANT USAGE ON SCHEMA %I TO %I', s.schema_name, u);
            EXECUTE format('GRANT SELECT ON ALL TABLES IN SCHEMA %I TO %I', s.schema_name, u);
            EXECUTE format('GRANT SELECT ON ALL SEQUENCES IN SCHEMA %I TO %I', s.schema_name, u);
        END LOOP;
    END LOOP;
END $$;
```

### Check: permissions for multiple users (read-only)

```sql
SELECT u.usename,
       has_database_privilege(u.usename, 'aop', 'CONNECT') AS can_connect,
       COUNT(*) FILTER (WHERE NOT has_table_privilege(u.usename, format('%I.%I', t.table_schema, t.table_name), 'SELECT')) AS tables_without_select
FROM (VALUES ('Arunchaube'), ('Vikaspal'), ('DeepaliChaudhari')) AS u(usename)
CROSS JOIN information_schema.tables t
WHERE t.table_schema NOT IN ('pg_catalog', 'information_schema')
GROUP BY u.usename;
```

### Check: table and view privileges for one user

```sql
SELECT schemaname, tablename,
       has_table_privilege('mdmutimf', obj, 'SELECT') AS can_read,
       has_table_privilege('mdmutimf', obj, 'INSERT') AS can_insert,
       has_table_privilege('mdmutimf', obj, 'UPDATE') AS can_update,
       has_table_privilege('mdmutimf', obj, 'DELETE') AS can_delete
FROM (
    SELECT schemaname, tablename,
           QUOTE_IDENT(schemaname) || '.' || QUOTE_IDENT(tablename) AS obj
    FROM pg_tables
    UNION ALL
    SELECT schemaname, viewname,
           QUOTE_IDENT(schemaname) || '.' || QUOTE_IDENT(viewname)
    FROM pg_views
) t
WHERE schemaname IN ('kyc_remediation', 'mdm_mapping', 'mdm_masters',
                     'mdm_staging', 'tda_prod', 'tda_uat')
ORDER BY schemaname, tablename;
```

---

## 4. Grant SELECT on Multiple Schemas

```sql
GRANT USAGE ON SCHEMA payments, schema2, schema3 TO ibeatsreaduser;

GRANT SELECT ON ALL TABLES IN SCHEMA payments, schema2, schema3 TO ibeatsreaduser;

GRANT SELECT ON ALL SEQUENCES IN SCHEMA payments, schema2, schema3 TO ibeatsreaduser;
```

---

## 5. Grant Read and Write on All Schemas and Tables

### Grant

```sql
DO $$
DECLARE
    s RECORD;
    u TEXT;
BEGIN
    FOREACH u IN ARRAY ARRAY['Arunchaube', 'Vikaspal', 'DeepaliChaudhari']
    LOOP
        FOR s IN
            SELECT schema_name
            FROM information_schema.schemata
            WHERE schema_name NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
              AND schema_name NOT LIKE 'pg_temp%'
              AND schema_name NOT LIKE 'pg_toast_temp%'
        LOOP
            EXECUTE format('GRANT USAGE ON SCHEMA %I TO %I', s.schema_name, u);
            EXECUTE format('GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA %I TO %I', s.schema_name, u);
            EXECUTE format('GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA %I TO %I', s.schema_name, u);
        END LOOP;
    END LOOP;
END $$;
```

### Check

```sql
SELECT n.nspname AS schema_name,
       has_schema_privilege(u.usename::name, n.oid, 'USAGE') AS schema_usage,
       count(c.oid) AS total_tables,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'SELECT'))     AS select_granted,
       count(*) FILTER (WHERE NOT has_table_privilege(u.usename::name, c.oid, 'SELECT')) AS select_not_granted,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'SELECT')
                          AND NOT (   has_table_privilege(u.usename::name, c.oid, 'INSERT')
                                   OR has_table_privilege(u.usename::name, c.oid, 'UPDATE')
                                   OR has_table_privilege(u.usename::name, c.oid, 'DELETE'))) AS read_only_tables,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'INSERT')
                           OR has_table_privilege(u.usename::name, c.oid, 'UPDATE')
                           OR has_table_privilege(u.usename::name, c.oid, 'DELETE'))  AS write_access_tables
FROM pg_namespace n
CROSS JOIN (VALUES ('appbadlav')) AS u(usename)
LEFT JOIN pg_class c
       ON c.relnamespace = n.oid
      AND c.relkind IN ('r','p')              -- tables and partitioned tables
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
  AND n.nspname NOT LIKE 'pg\_toast%'
  AND n.nspname NOT LIKE 'pg\_temp%'
GROUP BY n.nspname, n.oid, u.usename
ORDER BY n.nspname;
```

---

## 6. Change Owner

### Change table owner

```sql
DO $$
DECLARE
    r RECORD;
BEGIN
    FOR r IN
        SELECT schemaname, tablename
        FROM pg_tables
        WHERE schemaname = 'payments'
          AND tableowner = 'postgres'
    LOOP
        EXECUTE format('ALTER TABLE %I.%I OWNER TO %I',
                       r.schemaname, r.tablename, 'CMOTSWRITE');
    END LOOP;
END $$;
```

### Check table owner

```sql
SELECT tableowner, COUNT(*) AS total_tables
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
GROUP BY tableowner;


SELECT schemaname, tablename, tableowner
FROM pg_tables
WHERE schemaname = 'payments'
ORDER BY tablename;
```

### Change view owner

```sql
ALTER VIEW pwm.vw_ob_wpartydpauthsignlob OWNER TO new_owner;
```

### Check view owner

```sql
SELECT schemaname, viewname, viewowner
FROM pg_views
WHERE schemaname = 'pwm'
  AND viewname = 'vw_ob_wpartydpauthsignlob';
```

---

## 7. Get the Exact Row Count of Every Table

```sql
DO $$
DECLARE r RECORD; n BIGINT;
BEGIN
    FOR r IN SELECT schemaname, tablename FROM pg_tables
             WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
    LOOP
        EXECUTE format('SELECT count(*) FROM %I.%I', r.schemaname, r.tablename) INTO n;
        RAISE NOTICE '%.% = %', r.schemaname, r.tablename, n;
    END LOOP;
END $$;
```

---

## 8. Audit a User's Privileges

### Cluster level (superuser, create database)

```sql
SELECT usename, usesuper, usecreatedb
FROM pg_user
WHERE usename = 'mdmutimf';
```

### Groups and roles

```sql
SELECT g.groname
FROM pg_group g, pg_user u
WHERE u.usesysid = ANY(g.grolist)
  AND u.usename = 'mdmutimf';

SELECT role_name
FROM svv_user_grants
WHERE user_name = 'mdmutimf';
```

### Database level (run for each database you care about)

```sql
SELECT current_database(),
       has_database_privilege('mdmutimf', current_database(), 'CREATE') AS has_create,
       has_database_privilege('mdmutimf', current_database(), 'TEMP')   AS has_temp;
```

### Schema level

```sql
SELECT nspname AS schema_name,
       has_schema_privilege('mdmutimf', nspname, 'USAGE')  AS has_usage,
       has_schema_privilege('mdmutimf', nspname, 'CREATE') AS has_create
FROM pg_namespace
WHERE nspname NOT LIKE 'pg_%'
  AND nspname <> 'information_schema'
ORDER BY nspname;
```

```sql

SELECT 'mdmutimf' AS user_name,
       nspname AS schema_name,
       has_schema_privilege('mdmutimf', nspname, 'USAGE')  AS has_usage,
       has_schema_privilege('mdmutimf', nspname, 'CREATE') AS has_create
FROM pg_namespace
WHERE nspname NOT LIKE 'pg\_%'
  AND nspname <> 'information_schema'
ORDER BY nspname;
```


## 9. Schema Access for mdmutimf

### Grant read-only

```sql
GRANT USAGE ON SCHEMA kyc_remediation, mdm_mapping, mdm_masters,
    mdm_staging, mdmutimf, public, tda_prod, tda_uat TO mdmutimf;

GRANT SELECT ON ALL TABLES IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    mdmutimf, public, tda_prod, tda_uat TO mdmutimf;

GRANT SELECT ON ALL SEQUENCES IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    mdmutimf, public, tda_prod, tda_uat TO mdmutimf;

-- Future objects
ALTER DEFAULT PRIVILEGES FOR ROLE mdmadmin IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    public, tda_prod, tda_uat
GRANT SELECT ON TABLES TO mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE mdmadmin IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    public, tda_prod, tda_uat
GRANT SELECT ON SEQUENCES TO mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA mdmutimf
GRANT SELECT ON TABLES TO mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA mdmutimf
GRANT SELECT ON SEQUENCES TO mdmutimf;
```

### Revoke write access

```sql
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    mdmutimf, public, tda_prod, tda_uat FROM mdmutimf;

REVOKE USAGE ON ALL SEQUENCES IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    mdmutimf, public, tda_prod, tda_uat FROM mdmutimf;

REVOKE EXECUTE ON ALL FUNCTIONS IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    mdmutimf, public, tda_prod, tda_uat FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE mdmadmin IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    public, tda_prod, tda_uat
REVOKE INSERT, UPDATE, DELETE ON TABLES FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE mdmadmin IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    public, tda_prod, tda_uat
REVOKE USAGE ON SEQUENCES FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE mdmadmin IN SCHEMA
    kyc_remediation, mdm_mapping, mdm_masters, mdm_staging,
    public, tda_prod, tda_uat
REVOKE EXECUTE ON FUNCTIONS FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA mdmutimf
REVOKE INSERT, UPDATE, DELETE ON TABLES FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA mdmutimf
REVOKE USAGE ON SEQUENCES FROM mdmutimf;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA mdmutimf
REVOKE EXECUTE ON FUNCTIONS FROM mdmutimf;
```
