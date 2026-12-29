# MySQL DBA Command Reference

> Replace `<password>`, `<user>` and database names with your own values. Test risky commands before using them in production.

## Contents

- [Users and grants](#users-and-grants)
- [Database size](#database-size)
- [Table size and rows](#table-size-and-rows)
- [Slow queries](#slow-queries)
- [Dump extraction](#dump-extraction)
- [OS memory](#os-memory)
- [Triggers, variables and locks](#triggers-variables-and-locks)
- [Backup](#backup)
- [Restore](#restore)
- [Replication](#replication)
- [Processlist](#processlist)

## Users and grants

```sql
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, RELOAD, SHUTDOWN, PROCESS, FILE,
      REFERENCES, INDEX, ALTER, SHOW DATABASES, SUPER, CREATE TEMPORARY TABLES,
      LOCK TABLES, EXECUTE, REPLICATION SLAVE, REPLICATION CLIENT, CREATE VIEW,
      SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, CREATE USER, EVENT, TRIGGER,
      CREATE TABLESPACE, CREATE ROLE, DROP ROLE
ON *.* TO `<user>`@`%`;

SELECT user, host FROM mysql.user;
SHOW GRANTS FOR 'root'@'localhost';
```

## Database size

Earliest table creation time:

```sql
SELECT table_schema AS database_name, MIN(create_time) AS creation_time
FROM information_schema.tables
WHERE table_schema = 'YOUR_DATABASE_NAME'
GROUP BY table_schema;
```

Size by database (GB):

```sql
SELECT table_schema AS `Database`,
       ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 2) AS `Size (GB)`
FROM information_schema.tables
GROUP BY table_schema;
```

Total size of all databases:

```sql
SELECT ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 1) AS `Total Size (GB)`
FROM information_schema.tables;
```

Size and table count by database:

```sql
SELECT table_schema,
       SUM(data_length + index_length)/1024/1024 AS total_mb,
       SUM(data_length)/1024/1024 AS data_mb,
       SUM(index_length)/1024/1024 AS index_mb,
       COUNT(*) AS tables, CURDATE() AS today
FROM information_schema.tables
GROUP BY table_schema
ORDER BY 2 DESC;
```

Size by database and engine:

```sql
SELECT table_schema, engine,
       SUM(data_length + index_length)/1024/1024 AS total_mb,
       SUM(data_length)/1024/1024 AS data_mb,
       SUM(index_length)/1024/1024 AS index_mb,
       SUM(data_free)/1024/1024 AS data_free_mb,
       COUNT(*) AS tables, CURDATE() AS today
FROM information_schema.tables
GROUP BY table_schema, engine
ORDER BY 3 DESC;
```

Size by engine:

```sql
SELECT engine,
       SUM(data_length + index_length)/1024/1024 AS total_mb,
       SUM(data_length)/1024/1024 AS data_mb,
       SUM(index_length)/1024/1024 AS index_mb,
       SUM(data_free)/1024/1024 AS data_free_mb,
       COUNT(*) AS tables, CURDATE() AS today
FROM information_schema.tables
GROUP BY engine
ORDER BY 2 DESC;
```

Total data size, excluding system schemas:

```sql
SELECT data_bytes / POWER(1024,1) AS data_kb,
       data_bytes / POWER(1024,2) AS data_mb,
       data_bytes / POWER(1024,3) AS data_gb
FROM (SELECT SUM(data_length) AS data_bytes
      FROM information_schema.tables
      WHERE table_schema NOT IN ('information_schema','performance_schema','mysql')) a;
```

## Table size and rows

Table sizes in a database:

```sql
SELECT table_name, engine,
       ROUND((data_length + index_length)/1024/1024, 2) AS total_mb,
       ROUND(index_length/1024/1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = 'your_database_name'
ORDER BY (data_length + index_length) DESC;
```

Tables using a given engine:

```sql
SELECT table_schema, table_name, engine,
       (data_length + index_length)/1024/1024 AS total_mb,
       index_length/1024/1024 AS index_mb
FROM information_schema.tables
WHERE engine = 'InnoDB'
ORDER BY table_schema;
```

Row counts (estimates for InnoDB):

```sql
SELECT table_name, table_rows, data_length, index_length,
       ROUND((data_length + index_length)/1024/1024, 2) AS size_mb
FROM information_schema.tables
WHERE table_schema = 'DB_NAME'
UNION ALL
SELECT 'total', SUM(table_rows), SUM(data_length), SUM(index_length),
       SUM(ROUND((data_length + index_length)/1024/1024, 2))
FROM information_schema.tables
WHERE table_schema = 'DB_NAME';
```

Tables with more than 1 GB of free (fragmented) space:

```sql
SELECT table_schema, table_name, engine,
       (data_length + index_length)/1024/1024 AS size_mb,
       data_free/1024/1024/1024 AS frag_gb
FROM information_schema.tables
WHERE table_schema NOT IN ('mysql','performance_schema','information_schema')
  AND data_free/1024/1024/1024 > 1
ORDER BY frag_gb DESC;
```

Tables without a primary or unique key:

```sql
SELECT t.table_schema, t.table_name, t.table_rows, t.engine, t.data_length, t.index_length
FROM information_schema.tables t
JOIN information_schema.columns c
  ON t.table_schema = c.table_schema AND t.table_name = c.table_name
WHERE t.table_schema NOT IN ('mysql','information_schema','performance_schema','sys')
GROUP BY t.table_schema, t.table_name
HAVING SUM(IF(column_key IN ('PRI','UNI'), 1, 0)) = 0;
```

## Slow queries

Change the date, paths and file names as needed.

```bash
sed -n '/Time: 160216/,$p' Kino-VM-02-slow.log > /ntss_data/223sqdump.log
mysqldumpslow -s t -g "WHERE" /ntss_data/223sqdump.log > /home/infra.mg/slowdump223_20032016.log

sed -n '/Time: 160122/,$p' /ntss_data/mysql/slow-querys.log > /ntss_data/output.txt
mysqldumpslow -s t -g "WHERE" /ntss_data/output.txt > /home/infra.mg/slowdump138_31012016.log
```

```
cat /etc/my.cnf | grep slow
 
less /mnt/vol1/MysqlDB/mysql-slow.log | grep 2026-05-17
 
awk '/2026-12-27T00:00:14/,/2026-09-28T18:56:57/' /mnt/data/mysql/mysql-slow.log > /home/infra.mg/errorlog_271226.txt
 
sed -n '2026-12-27T00:00:14/,/2026-09-28T18:56:57/p' /mnt/data/mysql/mysql-slow.log > /home/infra.mg/errorlog_271226.txt
 
/home/infra.mg/scripts/sendEmail -f "nttin.db.mysql@global.ntt" -t "nttin.db.mysql@global.ntt" -a "/home/infra.mg/slowlog_271226.txt" -u "PFA" -s "202.87.39.93:25"

 ```

## Dump extraction

Single database from a full dump:

```bash
sed -n '/^-- Current Database: `database_name`/,/^-- Current Database: `/p' full_database.sql > database_name.sql
```

Single table from a database dump. Note the line numbers of the target table and the next one:

```bash
grep -n 'Table structure' database_name.sql
sed -n '46630,47049p' database_name.sql > single_table.sql
```

## OS memory

> ⚠️ Dropping caches (as root) can slow a busy server.

```bash
free && sync && echo 3 > /proc/sys/vm/drop_caches && free
```

Processes using swap:

```bash
for file in /proc/*/status; do awk '/VmSwap|Name/{printf $2 " " $3}END{print ""}' $file; done | sort -k 2 -n -r | less
```

## Triggers, variables and locks

```sql
SELECT * FROM information_schema.triggers\G
DROP TRIGGER update_TBLOrderVoucher;  -- permanent

SELECT VERSION();
SHOW GLOBAL VARIABLES LIKE 'general%';
SHOW GLOBAL VARIABLES LIKE 'datadir%';
SHOW VARIABLES LIKE 'lower_case_table_names';
SHOW VARIABLES LIKE '%char%';
SHOW VARIABLES LIKE '%collat%';
SHOW VARIABLES LIKE '%slow_query%';
SHOW VARIABLES LIKE 'long_query_time';
SHOW VARIABLES LIKE 'log_bin_trust_function_creators';
```

```bash
mysqld --verbose --help | grep mysql
```

Query states (to spot lock waits):

```sql
SELECT state, COUNT(*) FROM information_schema.processlist
WHERE command = 'Query'
GROUP BY state;
```

## Backup

On MySQL 8.0.26 and later, use `--source-data` instead of `--master-data`. Using `-p` alone prompts for the password.

All databases:

```bash
mysqldump -u root -p --triggers --routines --events --all-databases \
  --single-transaction --source-data=2 > all_db_backup.sql

mysqldump -u dbdump -p --triggers --routines --events --single-transaction \
  --log-error=/backup-mysql/backup_error_log/mysqldump_error.txt \
  --all-databases | gzip -c > /backup-mysql/all_db.sql.gz
```

Single database (with and without triggers):

```bash
mysqldump -u root -p vmfi --triggers --routines --events \
  --single-transaction --set-gtid-purged=OFF | gzip -c > vmfi.sql.gz

mysqldump -u root -p vmfi --skip-triggers \
  --single-transaction --set-gtid-purged=OFF | gzip -c > vmfi_no_triggers.sql.gz
```

Single table:

```bash
mysqldump -u root -p --routines --triggers --single-transaction \
  --log-error=/backup-mysql/backup_error_log/mysqldump_error_table.txt \
  sdms wb2_v_vbrk_vbrp2 | gzip -c > /backup-mysql/wb2_v_vbrk_vbrp2.sql.gz
```
Database backup (without Create)
```
mysqldump -u root -p --no-create-db --triggers --routines --events --all-databases \
  --single-transaction --source-data=2 > all_db_backup.sql
```

## Restore

> ⚠️ Restoring can overwrite existing data.

```bash
# One database from a full dump
mysql -u root -p --one-database mydatabase < dump.sql

# Compressed dump
gunzip < backup.sql.gz | mysql -u root -p database_name
```

## Replication

```sql
SELECT NOW();

SELECT @@global.hostname, @@global.port, @@global.server_uuid,
       @@global.gtid_purged, @@global.gtid_executed,
       GTID_SUBTRACT(@@global.gtid_executed, @@global.gtid_purged) AS in_binary_log\G

SHOW REPLICA STATUS\G
SELECT * FROM mysql.slave_master_info;
SELECT * FROM performance_schema.replication_group_member_stats\G
SELECT * FROM performance_schema.replication_group_members\G
SELECT * FROM performance_schema.replication_connection_status\G
SELECT * FROM performance_schema.replication_connection_configuration\G
SELECT * FROM performance_schema.replication_applier_status\G
SELECT * FROM performance_schema.replication_applier_configuration\G
SELECT * FROM performance_schema.replication_applier_status_by_coordinator\G
SELECT * FROM performance_schema.replication_applier_status_by_worker\G
```

### Replication tuning and errors

> ⚠️ Setting the value to `2` can lose about a second of transactions on an OS crash or power failure.

```sql
SHOW GLOBAL VARIABLES LIKE 'innodb_flush_log_at_trx_commit';
SET GLOBAL innodb_flush_log_at_trx_commit = 2;
```

> ⚠️ Skipping an event (non-GTID only) can leave the replica inconsistent. Check the error first.

```sql
STOP REPLICA;
SET GLOBAL sql_replica_skip_counter = 1;
START REPLICA;
```

## Processlist

```sql
SHOW PROCESSLIST;
SHOW FULL PROCESSLIST;
SELECT * FROM information_schema.processlist;
SELECT COUNT(*) FROM information_schema.processlist;

SELECT user, host, db, COUNT(*) FROM information_schema.processlist
GROUP BY user, host, db ORDER BY 4;

SELECT id, host, user, time, SUBSTR(info, 1, 100) FROM information_schema.processlist
WHERE command <> 'Sleep' ORDER BY time;

SELECT user, COUNT(*) FROM information_schema.processlist GROUP BY user;
SELECT host, COUNT(*) FROM information_schema.processlist GROUP BY host;
SELECT * FROM information_schema.processlist WHERE user = 'root';
SELECT * FROM information_schema.processlist WHERE info LIKE 'SELECT %';
SELECT db, AVG(time) FROM information_schema.processlist GROUP BY db;
```

Generate `KILL` statements for connections sleeping over 100 seconds (review before running):

```sql
SELECT CONCAT('KILL ', id, ';') FROM information_schema.processlist
WHERE command = 'Sleep' AND time > 100;
```

Amazon RDS only:

```sql
CALL mysql.rds_kill(process_id);
```
