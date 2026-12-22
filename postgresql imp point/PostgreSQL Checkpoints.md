# 🐘 PostgreSQL Checkpoints

> **Day 4 of 25 Days of PostgreSQL**
> The hidden balancing act between write performance and crash recovery

## ⚙️ Write Path: Where Checkpoints Fit In

```mermaid
flowchart LR
    App["Application<br/>INSERT / UPDATE / DELETE"]

    subgraph PG["PostgreSQL"]
        SB["Shared Buffers (memory)<br/>Modified / dirty pages"]
        WAL["WAL<br/>(Write-Ahead Log)"]
        CP["Checkpointer<br/>(background process)"]
        DF[("Data Files<br/>tables, indexes")]
    end

    App -->|"1. Execute transaction"| SB
    SB -->|"2. Generate WAL records"| WAL
    SB -->|"3. Periodic checkpoint"| CP
    CP -->|"Flush dirty pages"| DF
    CP -.->|"Write checkpoint record"| WAL
```

> 💾 **WAL is flushed to disk first**, before the related data pages are written.

During a checkpoint, PostgreSQL:

- ✅ Flushes dirty pages to the data files
- ✅ Writes a checkpoint record to the WAL
- ✅ Updates checkpoint metadata (`pg_control`)

## 🔄 Crash Recovery Flow

```mermaid
flowchart TD
    A["PostgreSQL restarts after a crash"] --> B["Finds the last checkpoint"]
    B --> C["Replays WAL from that checkpoint's redo point"]
    C --> D["✅ Database is restored to a consistent state"]
```

## 🎯 Why Checkpoints Matter

- ✅ Reduce crash recovery time
- ✅ Control WAL growth
- ✅ Flush dirty pages to data files
- ✅ Provide a consistent recovery point

## 🔧 Key Tuning Parameters

| Parameter | Default | Purpose |
|---|---|---|
| `checkpoint_timeout` | `5min` | Maximum time between automatic checkpoints |
| `max_wal_size` | `1GB` | Soft limit on WAL size that triggers a checkpoint |
| `checkpoint_completion_target` | `0.9` | Spreads checkpoint I/O over the interval |
| `checkpoint_warning` | `30s` | Logs a warning if WAL-triggered checkpoints happen too close together |

## 📌 Key Takeaway

> **WAL makes your data durable, checkpoints make recovery faster!**

The right checkpoint configuration balances write performance, disk I/O, and recovery time.

---

*Based on an infographic by @riteshsingh*
