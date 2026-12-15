# PostgreSQL User and Access Management Runbook

Run as `postgres` or an admin user. Replace names in `<angle brackets>`.

> [!WARNING]
> Never store real passwords in this file. Generate them with a password manager and share them through a secure channel.

---

## 1. Create users

```sql
CREATE USER "<username>" WITH PASSWORD '<strong_password>';
```

Example for several users:

```sql
CREATE USER "Arunchaube" WITH PASSWORD '<password1>';
CREATE USER "Vikaspal" WITH PASSWORD '<password2>';
CREATE USER "DeepaliChaudhari" WITH PASSWORD '<password3>';
```

> [!NOTE]
> Names with capital letters must always be double-quoted.

---

## 2. Read-only access

### 2.1 Connect to a database

```sql
GRANT CONNECT ON DATABASE aop TO "Arunchaube", "Vikaspal", "DeepaliChaudhari";
```

### 2.2 Read-only on one schema

```sql
GRANT USAGE ON SCHEMA application TO datastream_user;
GRANT SELECT ON ALL TABLES IN SCHEMA application TO datastream_user;
GRANT SELECT ON ALL SEQUENCES IN SCHEMA application TO datastream_user;

-- Future tables created by heiq_owner
ALTER DEFAULT PRIVILEGES FOR ROLE heiq_owner IN SCHEMA application
  GRANT SELECT ON TABLES TO datastream_user;
```

### 2.3 Read-only on all schemas (one user)

```sql
DO $$
DECLARE s RECORD;
BEGIN
  FOR s IN
    SELECT nspname FROM pg_namespace
    WHERE nspname NOT IN ('pg_catalog','information_schema')
      AND nspname NOT LIKE 'pg\_toast%'
      AND nspname NOT LIKE 'pg\_temp%'
  LOOP
    EXECUTE format('GRANT USAGE ON SCHEMA %I TO ibeatsreaduser', s.nspname);
    EXECUTE format('GRANT SELECT ON ALL TABLES IN SCHEMA %I TO ibeatsreaduser', s.nspname);
    EXECUTE format('GRANT SELECT ON ALL SEQUENCES IN SCHEMA %I TO ibeatsreaduser', s.nspname);
  END LOOP;
END $$;
```

### 2.4 Read-only on all schemas (multiple users)

```sql
DO $$
DECLARE s RECORD; u TEXT;
BEGIN
  FOREACH u IN ARRAY ARRAY['Arunchaube','Vikaspal','DeepaliChaudhari']
  LOOP
    FOR s IN
      SELECT schema_name FROM information_schema.schemata
      WHERE schema_name NOT IN ('pg_catalog','information_schema','pg_toast')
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

### 2.5 Read-only on one table or view

```sql
GRANT USAGE ON SCHEMA master TO cmotsread;
GRANT SELECT ON TABLE master.vw_segment_product_mapping TO cmotsread;
```

---

## 3. Read and write access

### 3.1 Read/write on one schema

```sql
GRANT CONNECT ON DATABASE rta_backend_test TO rta_owner;
GRANT USAGE ON SCHEMA public TO rta_owner;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO rta_owner;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO rta_owner;
```

### 3.2 Default privileges (future tables and sequences)

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO rta_owner;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT USAGE, SELECT, UPDATE ON SEQUENCES TO rta_owner;
```

> [!NOTE]
> Default privileges apply only to objects created by the role named in `FOR ROLE`.

### 3.3 Full access on one schema

```sql
GRANT CONNECT ON DATABASE csb TO db_csb;
GRANT USAGE ON SCHEMA digital_collections TO db_csb;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA digital_collections TO db_csb;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA digital_collections TO db_csb;
```

### 3.4 Specific rights on one table

```sql
GRANT SELECT, INSERT, UPDATE ON TABLE public.pan_verify_dtl TO "hrushikesh.sawant";
```

---

## 4. Revoke access

```sql
DO $$
DECLARE s RECORD;
BEGIN
  FOR s IN
    SELECT nspname FROM pg_namespace
    WHERE nspname NOT IN ('pg_catalog','information_schema')
      AND nspname NOT LIKE 'pg\_toast%'
      AND nspname NOT LIKE 'pg\_temp%'
  LOOP
    EXECUTE format('REVOKE SELECT ON ALL TABLES IN SCHEMA %I FROM appbadlav', s.nspname);
    EXECUTE format('REVOKE SELECT ON ALL SEQUENCES IN SCHEMA %I FROM appbadlav', s.nspname);
    EXECUTE format('REVOKE USAGE ON SCHEMA %I FROM appbadlav', s.nspname);
  END LOOP;
END $$;
```

---

## 5. Verify permissions

### 5.1 Read-only check for several users

```sql
SELECT u.usename,
       has_database_privilege(u.usename, 'aop', 'CONNECT') AS can_connect,
       COUNT(*) FILTER (WHERE NOT has_table_privilege(u.usename,
             format('%I.%I', t.table_schema, t.table_name), 'SELECT')) AS tables_without_select
FROM (VALUES ('Arunchaube'), ('Vikaspal'), ('DeepaliChaudhari')) AS u(usename)
CROSS JOIN information_schema.tables t
WHERE t.table_schema NOT IN ('pg_catalog','information_schema')
GROUP BY u.usename;
```

### 5.2 One user on one schema

```sql
SELECT u.usename, s.schema_name,
       has_schema_privilege(u.usename, s.schema_name, 'USAGE') AS schema_usage_granted,
       COUNT(t.table_name) FILTER (WHERE NOT has_table_privilege(u.usename,
             format('%I.%I', t.table_schema, t.table_name), 'SELECT')) AS tables_without_select
FROM (VALUES ('appbadlav')) AS u(usename)
CROSS JOIN (VALUES ('transactions')) AS s(schema_name)
LEFT JOIN information_schema.tables t ON t.table_schema = s.schema_name
GROUP BY u.usename, s.schema_name;
```

### 5.3 Summary per schema (table counts)

```sql
SELECT n.nspname AS schema_name,
       has_schema_privilege(u.usename::name, n.oid, 'USAGE') AS schema_usage,
       count(c.oid) AS total_tables,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'SELECT'))     AS select_granted,
       count(*) FILTER (WHERE NOT has_table_privilege(u.usename::name, c.oid, 'SELECT')) AS select_not_granted,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'SELECT')
                          AND NOT (has_table_privilege(u.usename::name, c.oid, 'INSERT')
                                OR has_table_privilege(u.usename::name, c.oid, 'UPDATE')
                                OR has_table_privilege(u.usename::name, c.oid, 'DELETE'))) AS read_only_tables,
       count(*) FILTER (WHERE has_table_privilege(u.usename::name, c.oid, 'INSERT')
                           OR has_table_privilege(u.usename::name, c.oid, 'UPDATE')
                           OR has_table_privilege(u.usename::name, c.oid, 'DELETE'))  AS write_access_tables
FROM pg_namespace n
CROSS JOIN (VALUES ('appbadlav')) AS u(usename)
LEFT JOIN pg_class c ON c.relnamespace = n.oid AND c.relkind IN ('r','p')
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
  AND n.nspname NOT LIKE 'pg\_toast%'
  AND n.nspname NOT LIKE 'pg\_temp%'
GROUP BY n.nspname, n.oid, u.usename
ORDER BY n.nspname;
```

### 5.4 Privileges per table (all tables)

```sql
SELECT u.usename AS user_name, n.nspname AS schema_name, c.relname AS table_name,
       CASE WHEN has_table_privilege(u.usename, c.oid, 'SELECT') THEN 'Yes' ELSE 'No' END AS "SELECT",
       CASE WHEN has_table_privilege(u.usename, c.oid, 'INSERT') THEN 'Yes' ELSE 'No' END AS "INSERT",
       CASE WHEN has_table_privilege(u.usename, c.oid, 'UPDATE') THEN 'Yes' ELSE 'No' END AS "UPDATE",
       CASE WHEN has_table_privilege(u.usename, c.oid, 'DELETE') THEN 'Yes' ELSE 'No' END AS "DELETE"
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
CROSS JOIN (VALUES ('datastream_user')) AS u(usename)
WHERE c.relkind IN ('r','p')
  AND n.nspname NOT IN ('pg_catalog','information_schema')
  AND n.nspname NOT LIKE
