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

## 2. Logical Backup (mysqldump)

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

---

## 3. Connection & Timeout Configurations

### Connection Timeout Thresholds

| Parameter | Default | Recommended OLTP Setting | Description |
|---|---|---|---|
| `wait_timeout` | 28800s (8h) | 300s – 600s | Idle time before closing non-interactive app/pool connections. |
| `interactive_timeout` | 28800s (8h) | 1800s – 3600s | Idle time before closing interactive CLI (`mysql` client) sessions. |

### Inspect and Set Connection Limits

```sql
-- Check max connection limit
SHOW VARIABLES LIKE 'max_connections';
SELECT @@max_connections;

-- Check active connected threads
SHOW STATUS LIKE 'Threads_connected';

-- Dynamic update (runtime)
SET GLOBAL max_connections = 1000;
```

---

## 4. Query Monitoring & Process Termination

### Active Queries via `information_schema.PROCESSLIST`

```sql
SELECT id, user, host, db, command, time, state, LEFT(info, 200) AS query
FROM information_schema.PROCESSLIST
WHERE command <> 'Sleep'
  AND id <> CONNECTION_ID()
ORDER BY time DESC;
```

### Active Queries via `performance_schema.threads`

```sql
SELECT processlist_id, processlist_user, processlist_db, processlist_command,
       processlist_time, processlist_state, processlist_info
FROM performance_schema.threads
WHERE type = 'FOREGROUND'
  AND processlist_command NOT IN ('Sleep', 'Daemon')
  AND processlist_id <> CONNECTION_ID()
ORDER BY processlist_time DESC;
```

### Filter Out Replication & System Background Threads

```sql
SELECT id, user, db, command, time, state, LEFT(info, 200) AS query
FROM information_schema.PROCESSLIST
WHERE command NOT IN ('Sleep', 'Daemon')
  AND id <> CONNECTION_ID()
  AND user NOT IN ('system user', 'event_scheduler')
ORDER BY time DESC;
```

### Terminate Queries / Sessions

```sql
-- Stop long-running query execution without killing client session
KILL QUERY 12345;

-- Terminate client connection completely
KILL 12345;
```

> **Note on PostgreSQL Syntax:** Commands like `SELECT pid, usename FROM pg_stat_activity ... \watch 1` are native to **PostgreSQL**, not MySQL. For continuous monitoring in MySQL CLI, invoke via the Linux shell: `watch -n 1 "mysqladmin -u root -p processlist"`.

---

## 5. User & Privilege Management

### User Provisioning & Revocation

```sql
-- 1. Create user with restricted host IP
CREATE USER 'ibeatsreaduser'@'Host_IP' IDENTIFIED BY 'YourStrongPassword';

-- 2. Grant permissions based on required scope
-- Scope: Single database (all tables)
GRANT SELECT ON your_database.* TO 'ibeatsreaduser'@'%';

-- Scope: Specific table only
GRANT SELECT ON your_database.table_name TO 'ibeatsreaduser'@'%';

-- Scope: All databases global read
GRANT SELECT ON *.* TO 'ibeatsreaduser'@'%';

-- 3. Revoke permissions
REVOKE SELECT ON your_database.* FROM 'ibeatsreaduser'@'%';

-- 4. Apply changes
FLUSH PRIVILEGES;
```

---

## 6. Replication Lag Recovery (Throughput Tuning)

| Variable | High Durability (ACID) | Recovery Mode (Catch up lag) | Impact |
|---|---|---|---|
| `sync_binlog` | `1` | `0` or `100`–`400` | Reduces OS sync writes to disk per binary log transaction. |
| `innodb_flush_log_at_trx_commit` | `1` | `2` | Flushes redo log to OS cache each transaction instead of fsync to disk. |

### Temporary Catch-up Tuning

```sql
-- Check current durability values
SHOW GLOBAL VARIABLES LIKE '%sync_binlog%';
SHOW GLOBAL VARIABLES LIKE '%innodb_flush_log_at_trx_commit%';

-- Set relaxed sync for fast replica catch-up (Run on Replica only)
SET GLOBAL sync_binlog = 400;
SET GLOBAL innodb_flush_log_at_trx_commit = 2;

-- Restore ACID durability once lag is zero
SET GLOBAL sync_binlog = 1;
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
```

---

## 7. Slow Query Log Extraction & Delivery

### Inspect Slow Query Log Configuration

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

### Extract Log Segments by Date Range (Linux CLI)

```bash
# Verify configuration in my.cnf
grep -i slow /etc/my.cnf

# Method 1: AWK timestamp filter (ISO formatted logs)
awk '/^# Time:/ {f = (\$3 >= "2026-12-26T18:30:00" && \$3 < "2026-12-27T18:30:00")} f' \
  /var/lib/mysql/slow.log > /tmp/slow_27dec.log

# Method 2: Extract between exact start and end timestamps
sed -n '/2026-12-27T00:00:14/,/2026-12-27T18:56:57/p' \
  /mnt/data/mysql/mysql-slow.log > /home/infra.mg/errorlog_271226.txt
```

### Dispatch Extracted Log via SMTP Relay

```bash
/home/infra.mg/scripts/sendEmail \
  -f "nttin.db.mysql@global.ntt" \
  -t "nttin.db.mysql@global.ntt" \
  -a "/home/infra.mg/errorlog_271226.txt" \
  -u "Slow Query Log Report - 27 Dec" \
  -s "202.87.39.93:25"
```

---

## 8. Replication Status Inspection

### Check Source (Master) Binary Log Position

```sql
-- MySQL 8.2 and later
SHOW BINARY LOG STATUS;

-- MySQL 8.0 and earlier
SHOW MASTER STATUS;
```

### Check Replica Status & Binlog Storage

```sql
-- Check replica thread health and lag
SHOW REPLICA STATUS\G

-- Legacy syntax for MySQL 5.7 / early 8.0
SHOW SLAVE STATUS\G

-- Inspect binary logging state and data directory
SHOW VARIABLES LIKE 'log_bin%';
SHOW VARIABLES LIKE 'datadir';
```

### Inspect Stored Replication Positions (Tables)

```sql
-- Applied relay log coordinates
SELECT Master_log_name, Master_log_pos FROM mysql.slave_relay_log_info;

-- Downloaded master log coordinates
SELECT Master_log_name, Master_log_pos FROM mysql.slave_master_info;
```
