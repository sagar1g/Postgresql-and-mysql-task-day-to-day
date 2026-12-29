# MySQL DBA Operations Runbook

---

## 1. Security Compliance & Authentication

### 1.1 Disable MySQL Command History (CIS / Audit Finding 1.3)

#### Immediate File Clean & Symlink Redirection
```bash
# Clean existing history files across system accounts
find /home /root -name ".mysql_history" -exec rm -f {} \;

# Link root history permanently to /dev/null
ln -sf /dev/null /root/.mysql_history
```

#### Global Persistent Environment Enforcement
```bash
# Enforce MYSQL_HISTFILE=/dev/null across all user shell sessions
printf '#!/bin/sh\nexport MYSQL_HISTFILE=/dev/null\n' > /etc/profile.d/disable_mysql_history.sh
chmod 644 /etc/profile.d/disable_mysql_history.sh
source /etc/profile.d/disable_mysql_history.sh
```

### 1.2 User Authentication Plugin Management
```sql
-- MySQL 8.0 legacy compatibility (native password)
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'MyStrongPassword';

-- MySQL 8.0 / 8.4+ recommended default
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'MyStrongPassword';

FLUSH PRIVILEGES;
```

### 1.3 Transport Security Enforcement (SSL/TLS)
```sql
-- Verify if encrypted connections are strictly enforced
SHOW GLOBAL VARIABLES LIKE 'require_secure_transport%';

-- Enable TLS enforcement dynamically (clients without SSL will be rejected)
SET GLOBAL require_secure_transport = ON;
```

---

## 2. User & Privilege Management

### 2.1 Security Scanner / Read-Only Auditor Account (Tenable / Nessus)
```sql
-- Create dedicated read-only auditor account
CREATE USER 'tanableuser'@'localhost' IDENTIFIED BY 'StrongScannerPass123!';

-- Grant global SELECT privilege
GRANT SELECT ON *.* TO 'tanableuser'@'localhost';

-- Verify and flush privileges
SHOW GRANTS FOR 'tanableuser'@'localhost';
FLUSH PRIVILEGES;
```

### 2.2 Application & Analyst User Provisioning
```sql
-- 1. Create account with restricted host IP
CREATE USER 'ibeatsreaduser'@'Host_IP' IDENTIFIED BY 'YourStrongPassword';

-- 2. Grant privileges based on required scope:
-- Single Database (All Tables)
GRANT SELECT ON your_database.* TO 'ibeatsreaduser'@'%';

-- Specific Table Only
GRANT SELECT ON your_database.table_name TO 'ibeatsreaduser'@'%';

-- Global Read Access
GRANT SELECT ON *.* TO 'ibeatsreaduser'@'%';

-- 3. Revoke privileges when necessary
REVOKE SELECT ON your_database.* FROM 'ibeatsreaduser'@'%';

-- 4. Apply privilege alterations
FLUSH PRIVILEGES;
```

---

## 3. Maintenance Pre-Checks

### 3.1 Linux OS-Level Pre-Check Script
```bash
{
  echo "=== OS Timestamp ==="; date;
  echo "=== Hostname ==="; hostname;
  echo "=== Network Routing ==="; ip r l;
  echo "=== Memory Usage ==="; free -m;
  echo "=== Disk Utilization ==="; df -h;
  echo "=== CPU Hardware Info ==="; lscpu;
  echo "=== MySQL Running Processes ==="; ps -ef | grep -i mysql;
  echo "=== MySQL Base Config ==="; cat /etc/my.cnf;
  echo "=== Data Directory Disk Footprint ==="; du -sh /mysql/data;
  echo "=== MySQL Engine Version ==="; mysql -V;
} >> /home/infra.mg/prechecks_linux_$(date +%d%m%Y).txt
```

### 3.2 MySQL Database-Level Diagnostic Pre-Check Script
```sql
-- Start capture session
tee /home/infra.mg/prechecks_mysql_04072026.txt

-- Engine uptime and basic status
status;

-- Configured users and source host constraints
SELECT user, host FROM mysql.user;

-- Inventory of hosted schemas
SHOW DATABASES;

-- Cumulative storage footprint per database (in MB)
SELECT table_schema AS "DB Name",
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS "DB Size in MB"
FROM information_schema.tables
GROUP BY table_schema;

-- Detect active connected replicas streaming binary logs
SELECT SUBSTRING_INDEX(host, ':', 1) AS "Replica IP Address"
FROM information_schema.processlist
WHERE command = 'Binlog Dump';

-- Replica replication health check
SHOW REPLICA STATUS\G

-- Terminate capture session
notee
```

---

## 4. Storage & Capacity Sizing

### 4.1 Database-Level Storage Utilization (in GB)
```sql
SELECT table_schema AS "Database Name",
       ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 2) AS "Size (GB)"
FROM information_schema.tables
GROUP BY table_schema
ORDER BY SUM(data_length + index_length) DESC;
```

### 4.2 Table-Level Storage Utilization (in MB)
```sql
SELECT TABLE_NAME,
       ROUND((DATA_LENGTH + INDEX_LENGTH) / 1024 / 1024, 2) AS Size_MB
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'your_database_name'
ORDER BY (DATA_LENGTH + INDEX_LENGTH) DESC;
```

---

## 5. Connections, Limits & Timeout Governance

### 5.1 Timeout Threshold Defaults

| Parameter | Default Value | Recommended Production Setting | Functional Purpose |
|---|---|---|---|
| `wait_timeout` | 28800s (8h) | 300s – 600s | Idle duration before terminating non-interactive application pool connections. |
| `interactive_timeout` | 28800s (8h) | 1800s – 3600s | Idle duration before terminating CLI interactive client (`mysql`) sessions. |

### 5.2 Connection Concurrency Inspection & Limits
```sql
-- Query configured maximum concurrent client capacity
SHOW VARIABLES LIKE 'max_connections';
SELECT @@max_connections;

-- Query current actively connected threads
SHOW STATUS LIKE 'Threads_connected';

-- Dynamic update (runtime change without server restart)
SET GLOBAL max_connections = 1000;
```

---

## 6. Process Monitoring & Session Termination

### 6.1 Inspect Active Queries via `information_schema.PROCESSLIST`
```sql
SELECT id, user, host, db, command, time, state, LEFT(info, 200) AS query
FROM information_schema.PROCESSLIST
WHERE command <> 'Sleep'
  AND id <> CONNECTION_ID()
ORDER BY time DESC;
```

### 6.2 Inspect Active Queries via `performance_schema.threads`
```sql
SELECT processlist_id, processlist_user, processlist_db, processlist_command,
       processlist_time, processlist_state, processlist_info
FROM performance_schema.threads
WHERE type = 'FOREGROUND'
  AND processlist_command NOT IN ('Sleep', 'Daemon')
  AND processlist_id <> CONNECTION_ID()
ORDER BY processlist_time DESC;
```

### 6.3 Filter Out System & Replication Background Workers
```sql
SELECT id, user, db, command, time, state, LEFT(info, 200) AS query
FROM information_schema.PROCESSLIST
WHERE command NOT IN ('Sleep', 'Daemon')
  AND id <> CONNECTION_ID()
  AND user NOT IN ('system user', 'event_scheduler')
ORDER BY time DESC;
```

### 6.4 Terminate Runaway Queries & Connections
```sql
-- Abort query execution while preserving client connection socket
KILL QUERY 12345;

-- Disconnect client connection and close socket
KILL 12345;
```

> **Cross-Engine Advisory:** Queries utilizing `pg_stat_activity` or `\watch 1` are proprietary to **PostgreSQL**. To implement terminal polling in MySQL, execute via the Linux shell: `watch -n 1 "mysqladmin -u root -p processlist"`.

---

## 7. Logical Backup, Verification & Recovery

### 7.1 Single-Schema AWS RDS Logical Export (mysqldump)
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

### 7.2 Full Instance Export from Docker Container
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

### 7.3 Gzip Backup File Integrity Verification
```bash
# Decompress stream to tail output to confirm clean dump completion tag
zcat /backup/unused_DB_Backup_before_drop_25102026.sql.gz | tail -20
```

### 7.4 Restore Compressed Backup Archive (`.sql.gz`)
```bash
gunzip < /home/infra.mg/all_db_17_07_25-233801.sql.gz | mysql -u root -p > /home/infra.mg/restore_180725.log 2>&1
```

---

## 8. Replication Administration & Error Handling

### 8.1 Replication Status & Coordinate Inspection
```sql
-- Check Source (Master) current binlog coordinates
SHOW BINARY LOG STATUS;   -- MySQL 8.2+
SHOW MASTER STATUS;       -- MySQL 8.0 and earlier

-- Check Replica sync health and replication lag
SHOW REPLICA STATUS\G     -- MySQL 8.0.22+
SHOW SLAVE STATUS\G       -- MySQL 5.7 / Legacy

-- Verify binary logging configuration & path
SHOW VARIABLES LIKE 'log_bin%';
SHOW VARIABLES LIKE 'datadir';

-- Read persisted transaction positions on replica
SELECT Master_log_name, Master_log_pos FROM mysql.slave_relay_log_info;
SELECT Master_log_name, Master_log_pos FROM mysql.slave_master_info;
```

### 8.2 Resolve Replication Error 1032 (`HA_ERR_KEY_NOT_FOUND`)
Error 1032 occurs on row-based replication when an update or delete targets a primary key missing on the replica:

```sql
-- 1. Stop replication worker threads
STOP REPLICA; -- or STOP SLAVE;

-- 2. Switch to idempotent execution mode
-- MySQL 8.0.26+ syntax:
SET GLOBAL replica_exec_mode = 'IDEMPOTENT';

-- Legacy / MySQL 5.7 syntax:
SET GLOBAL slave_exec_mode = 'IDEMPOTENT';

-- 3. Restart replication and verify convergence
START REPLICA; -- or START SLAVE;
SHOW REPLICA STATUS\G

-- 4. Re-enable strict replication mode once lag clears
STOP REPLICA;
SET GLOBAL replica_exec_mode = 'STRICT'; -- or SET GLOBAL slave_exec_mode = 'STRICT';
START REPLICA;
SHOW REPLICA STATUS\G
```

### 8.3 Replication Catch-Up Throughput Tuning (Reducing Lag)

| Parameter | ACID Durability Mode | Catch-Up Mode (High IOPS) | Functional Description |
|---|---|---|---|
| `sync_binlog` | `1` | `400` – `500` | Controls frequency of binary log fsync writes to disk. |
| `innodb_flush_log_at_trx_commit` | `1` | `2` | Writes redo log to OS cache per transaction; flushes to disk once per second. |

```sql
-- Inspect current persistence settings
SHOW GLOBAL VARIABLES LIKE '%sync_binlog%';
SHOW GLOBAL VARIABLES LIKE '%trx%';

-- Apply high-throughput settings on the Replica host
SET GLOBAL sync_binlog = 400;
SET GLOBAL innodb_flush_log_at_trx_commit = 2;

-- Restore standard ACID compliance once replication delay reaches 0s
SET GLOBAL sync_binlog = 1;
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
```

---

## 9. Slow Query Log Extraction & Alerting

### 9.1 Inspect Slow Query Engine Configuration
```sql
SHOW VARIABLES WHERE Variable_name IN (
  'slow_query_log',
  'slow_query_log_file',
  'long_query_time',
  'log_output',
  'log_timestamps',
  'system_time_zone'
);
```

### 9.2 Extract Slow Query Logs by Timestamp (Linux CLI)
```bash
# Verify log directory path defined in configuration
grep -i slow /etc/my.cnf

# Method 1: AWK timestamp filter (ISO formatted logs)
awk '/^# Time:/ {f = (\$3 >= "2026-12-26T18:30:00" && \$3 < "2026-12-27T18:30:00")} f' \
  /var/lib/mysql/slow.log > /tmp/slow_27dec.log

# Method 2: SED string match between explicit start and end markers
sed -n '/2026-12-27T00:00:14/,/2026-12-27T18:56:57/p' \
  /mnt/data/mysql/mysql-slow.log > /home/infra.mg/errorlog_271226.txt
```

### 9.3 Transmit Extracted Reports via SMTP Relay
```bash
/home/infra.mg/scripts/sendEmail \
  -f "nttin.db.mysql@global.ntt" \
  -t "nttin.db.mysql@global.ntt" \
  -a "/home/infra.mg/errorlog_271226.txt" \
  -u "Slow Query Log Diagnostic Extract" \
  -s "202.87.39.93:25"
```
