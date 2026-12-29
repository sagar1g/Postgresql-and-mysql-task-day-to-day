# MySQL DBA Operations Runbook

---

## 1. Authentication Plugin & Transport Security

### Update User Authentication Plugin

```sql
-- MySQL 8.0 compatible (legacy native password)
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'MyStrongPassword';

-- MySQL 8.0 / 8.4+ recommended default
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'MyStrongPassword';

FLUSH PRIVILEGES;
```

### Verify SSL/TLS Transport Enforcement

```sql
-- Check if SSL/TLS is strictly required for incoming connections
SHOW GLOBAL VARIABLES LIKE 'require_secure_transport%';
```

---

## 2. User & Privilege Management

### Read-Only Auditor / Security Scanner User (Tenable / Nessus)

```sql
-- Create read-only user (replace password with secure credential)
CREATE USER 'tanableuser'@'localhost' IDENTIFIED BY 'StrongPassword123!';

-- Grant global read privileges
GRANT SELECT ON *.* TO 'tanableuser'@'localhost';

-- Verify and flush privileges
SHOW GRANTS FOR 'tanableuser'@'localhost';
FLUSH PRIVILEGES;
```

### Application / Analyst User Provisioning

```sql
-- Create user with restricted host IP
CREATE USER 'ibeatsreaduser'@'Host_IP' IDENTIFIED BY 'YourStrongPassword';

-- Scope: Single database (all tables)
GRANT SELECT ON your_database.* TO 'ibeatsreaduser'@'%';

-- Scope: Specific table only
GRANT SELECT ON your_database.table_name TO 'ibeatsreaduser'@'%';

-- Scope: All databases global read
GRANT SELECT ON *.* TO 'ibeatsreaduser'@'%';

-- Revoke permissions
REVOKE SELECT ON your_database.* FROM 'ibeatsreaduser'@'%';

-- Apply changes
FLUSH PRIVILEGES;
```

---

## 3. Logical Backup & Restore (mysqldump & Gzip)

### Export AWS RDS MySQL Database to Local Storage

```powershell
mysqldump -u administrator -p \
  -h edelweisssfin-uat.cjlds90gp3ah.ap-south-1.rds.amazonaws.com \
  -P 3306 \
  --triggers \
  --routines \
  --events \
  --single-transaction \
  --lock-tables=false \
  --max_allowed_packet=1024M \
  --set-gtid-purged=OFF \
  --log-error=C:\mysql\uat_nuvama.txt \
  uat_nuvama > C:\mysql\uat_nuvama_11_12.sql
```

### Export All Databases from Docker Container

```bash
docker exec Hdfc-Mysql-Master-Prod-Final mysqldump \
  -u dbdump \
  -p'@pass@1234A' \
  --all-databases \
  --triggers \
  --routines \
  --events \
  --single-transaction \
  --lock-tables=false \
  --max_allowed_packet=1024M \
  --source-data=2 \
  --force \
  --quick > /backup/Hdfc-Mysql-Master-Prod-Final_$(date +%F).sql
```

### Verify Gzip Backup File Integrity

```bash
# Verify file integrity and inspect the last 20 lines (checks for clean completion dump tag)
zcat /backup/unused_DB_Backup_before_drop_25102026.sql.gz | tail -20
```

### Restore Compressed Backup (`.sql.gz`) with Logging

```bash
gunzip < /home/infra.mg/all_db_17_07_25-233801.sql.gz | mysql -u root -p > /home/infra.mg/restore_180725.log 2>&1
```

---

## 4. Database & Table Sizing Inquiries

### Database-Level Size Summary (in GB)

```sql
SELECT table_schema AS "Database Name",
       ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 2) AS "Size (GB)"
FROM information_schema.tables
GROUP BY table_schema
ORDER BY SUM(data_length + index_length) DESC;
```

### Table-Level Size Summary for Specific Database (in MB)

```sql
SELECT TABLE_NAME,
       ROUND((DATA_LENGTH + INDEX_LENGTH) / 1024 / 1024, 2) AS Size_MB
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'your_database_name'
ORDER BY (DATA_LENGTH + INDEX_LENGTH) DESC;
```

---

## 5. Replication Monitoring & Troubleshooting

### Check Source & Replica Status

```sql
-- Source current log position
SHOW BINARY LOG STATUS;   -- MySQL 8.2+
SHOW MASTER STATUS;       -- MySQL 8.0

-- Replica status
SHOW REPLICA STATUS\G     -- MySQL 8.0.22+
SHOW SLAVE STATUS\G       -- MySQL 5.7 / Legacy

-- Verify binary logging state and storage directory
SHOW VARIABLES LIKE 'log_bin%';
SHOW VARIABLES LIKE 'datadir';

-- Check persisted coordinates
SELECT Master_log_name, Master_log_pos FROM mysql.slave_relay_log_info;
SELECT Master_log_name, Master_log_pos FROM mysql.slave_master_info;
```

### Resolve Replication Error 1032 (`HA_ERR_KEY_NOT_FOUND`)

Error 1032 occurs when a record to be updated or deleted is missing on the replica. Use idempotent mode temporarily to bypass the missing row error:

```sql
-- Step 1: Stop replica worker
STOP REPLICA;

-- Step 2: Switch execution mode to idempotent (ignores duplicate key and missing key errors)
-- MySQL 8.0.26+ syntax:
SET GLOBAL replica_exec_mode = 'IDEMPOTENT';

-- Legacy / MySQL 5.7 syntax:
SET GLOBAL slave_exec_mode = 'IDEMPOTENT';

-- Step 3: Start replica and monitor progress
START REPLICA;
SHOW REPLICA STATUS\G

-- Step 4: Once past error 1032, revert to strict mode
STOP REPLICA;
SET GLOBAL replica_exec_mode = 'STRICT'; -- or slave_exec_mode = 'STRICT'
START REPLICA;
SHOW REPLICA STATUS\G
```

### Replication Lag Tuning (Fast Catch-up)

```sql
-- Check current durability values
SHOW GLOBAL VARIABLES LIKE '%sync_binlog%';
SHOW GLOBAL VARIABLES LIKE '%trx%';

-- Set relaxed sync parameters for high-throughput replica catch-up (Run on Replica only)
SET GLOBAL sync_binlog = 400;                     -- Alternative: 500
SET GLOBAL innodb_flush_log_at_trx_commit = 2;

-- Restore ACID durability once lag returns to 0 seconds
SET GLOBAL sync_binlog = 1;
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
```

---

## 6. Prechecks (Health Checks Before Maintenance)

### Linux Host-Level Precheck Script

```bash
{
  echo "=== OS Timestamp ==="; date;
  echo "=== Hostname ==="; hostname;
  echo "=== Network Routing ==="; ip r l;
  echo "=== Memory Usage ==="; free -m;
  echo "=== Disk Utilization ==="; df -h;
  echo "=== CPU Hardware Info ==="; lscpu;
  echo "=== MySQL Processes ==="; ps -ef | grep -i mysql;
  echo "=== MySQL Config (my.cnf) ==="; cat /etc/my.cnf;
  echo "=== MySQL Data Dir Size ==="; du -sh /mysql/data;
  echo "=== MySQL Binary Version ==="; mysql -V;
} >> /home/infra.mg/prechecks_linux_$(date +%d%m%Y).txt
```

### MySQL Database-Level Precheck Script

Execute inside the MySQL client to record all diagnostic states via `tee`:

```sql
-- Start logging output
tee /home/infra.mg/prechecks_mysql_04072026.txt

-- Server status and uptime
status;

-- Users and authorized hosts
SELECT user, host FROM mysql.user;

-- Existing databases
SHOW DATABASES;

-- Total size per database (in MB)
SELECT table_schema AS "DB Name",
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS "DB Size in MB"
FROM information_schema.tables
GROUP BY table_schema;

-- Active replica connections streaming binlogs
SELECT SUBSTRING_INDEX(host, ':', 1) AS "Replica IP Address"
FROM information_schema.processlist
WHERE command = 'Binlog Dump';

-- Replica health status
SHOW REPLICA STATUS\G

-- Stop logging output
notee
```

---

## 7. Process Monitoring & Slow Query Logs

### Active Running Queries & Terminating Stuck Sessions

```sql
-- Filter active running queries (excluding sleep and self)
SELECT id, user, host, db, command, time, state, LEFT(info, 200) AS query
FROM information_schema.PROCESSLIST
WHERE command NOT IN ('Sleep', 'Daemon')
  AND id <> CONNECTION_ID()
  AND user NOT IN ('system user', 'event_scheduler')
ORDER BY time DESC;

-- Terminate queries
KILL QUERY 12345; -- Cancels query execution, preserves connection
KILL 12345;       -- Closes connection entirely
```

### Slow Query Log Filtering & Email Notification

```bash
# Verify configuration
SHOW VARIABLES WHERE Variable_name IN ('slow_query_log','slow_query_log_file','long_query_time','log_output');

# Extract logs between specific time windows
awk '/^# Time:/ {f = (\$3 >= "2026-12-26T18:30:00" && \$3 < "2026-12-27T18:30:00")} f' \
  /var/lib/mysql/slow.log > /tmp/slow_27dec.log

# Send extracted report via email
/home/infra.mg/scripts/sendEmail \
  -f "nttin.db.mysql@global.ntt" \
  -t "nttin.db.mysql@global.ntt" \
  -a "/tmp/slow_27dec.log" \
  -u "Slow Query Log Report" \
  -s "202.87.39.93:25"
```
