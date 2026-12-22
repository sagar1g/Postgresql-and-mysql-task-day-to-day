# 🐘 PostgreSQL WAL (Write-Ahead Logging)

> **Day 3 of 25 Days of PostgreSQL**
> The foundation of durability and crash recovery

## 💡 What is WAL?

An append-only log that records every change (`INSERT` / `UPDATE` / `DELETE`) **before** the actual data pages are written to disk.

## ⚙️ How It Works

```mermaid
flowchart LR
    App["Application<br/>INSERT / UPDATE / DELETE"]

    subgraph PG["PostgreSQL"]
        SB["Shared Buffers (memory)<br/>Modified / dirty pages"]
        WAL["WAL Buffers (memory)<br/>Write-Ahead Log"]
        WF[("WAL Files<br/>append-only")]
        DF[("Data Files<br/>tables, indexes")]
    end

    App -->|"1. Execute transaction"| SB
    SB -->|"2. Generate WAL records"| WAL
    WAL -->|"3. Flush to disk (fsync)"| WF
    SB -.->|"4. Write dirty pages later"| DF
```

1. **Execute transaction:** The application's changes are applied to pages in shared buffers.
2. **Generate WAL records:** Each change is recorded in the WAL.
3. **Flush WAL to disk:** WAL is `fsync`ed to the WAL files, by default before a commit is reported as successful.
4. **Write dirty pages:** The Background Writer or Checkpointer writes them to the data files later.

## 🔄 Crash Recovery Flow

```mermaid
flowchart TD
    A["PostgreSQL restarts after a crash"] --> B["Finds the last valid checkpoint"]
    B --> C["Replays WAL records after the checkpoint"]
    C --> D["✅ Database is restored to a consistent state"]
```

## 🎯 Why It Matters

| Benefit | Description |
|---|---|
| **Crash recovery** | Replay WAL to restore data |
| **Transaction durability** | Committed changes survive |
| **Streaming replication** | Send WAL to replicas |
| **Point-in-Time Recovery (PITR)** | Restore to a specific time using a base backup and archived WAL |

## 📌 Key Takeaway

> **WAL first, data pages later!**

WAL is what makes PostgreSQL durable, recoverable, and highly reliable.

---

*Based on an infographic by @riteshsingh*
