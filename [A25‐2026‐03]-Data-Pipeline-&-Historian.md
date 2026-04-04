`[A25-2026-03] Data Pipeline & Historian` | Author: `Jaspher Galvez` | Last Updated: April 2026

---

## 1. Purpose
This article documents the flow of telemetry data from the PLC into long-term storage, the database schema, and the industrial-standard **Tiered Data Strategy** implemented to ensure system stability and performance across months of continuous operation.

---

## 2. Overview
Every tag value read from the PLC follows two distinct paths:
1.  **Live Path:** Updates `global_state` in-memory for immediate 1Hz dashboard visualization.
2.  **Persistence Path:** Enqueued for batch processing and long-term storage in the database.

---

## 3. Pipeline Architecture

```text
PLC Poller Thread (1Hz)
│
├── Update: global_state.live_data[tag] = value   (Live Path)
└── Enqueue: (tag_id, value, ts) -> historian_queue (Persistence Path)
      │
      ▼
historian_queue (Thread-safe Queue)
      │
      ▼
Historian Worker (Asyncio Task)
      │
      ├── Drains queue in batches (up to 500 items)
      └── Routes value to correct column based on datatype (float, int, bool)
            │
            ▼
PostgreSQL + TimescaleDB (historian.historian hypertable)
```

---

## 4. Tiered Data Strategy (Retention & Storage)
As of the latest update, the system has transitioned from indefinite storage to a tiered model. This prevents database "overload" crashes caused by the high volume of high-resolution telemetry (which peaked at ~72 million rows in the initial months of operation).

### A. Retention Policies (The "Safety Valve")
*   **Implementation:** An automated TimescaleDB policy purges high-resolution raw data from the `historian.historian` table once it is older than **30 days**.
*   **What it solved:** This prevents the database from growing infinitely and exhausting the Raspberry Pi's limited disk space, ensuring system stability over years of operation.

### B. Continuous Aggregation (Strategic History)
*   **Implementation:** A permanent materialized summary table (`historian.historian_hourly`) pre-summarizes raw data into 1-hour buckets using the `MAX()` value for each tag.
*   **Why:** This allows the system to keep a permanent "Strategic History" while deleting the "Operational Noise" (raw data). Even after raw points are purged, the hourly summaries remain as a permanent record for "All-Time" trend analysis.

---

## 5. Tiered Query Strategy (Retrieval)
To maintain high UI performance, the API automatically selects the most appropriate query strategy based on the requested time range. This resolved the **OOM (Out-of-Memory) Killer** bug that occurred when users requested massive datasets.

| Request Range | Source Table | Strategy |
| :--- | :--- | :--- |
| **< 30 Minutes** | `historian.historian` | Raw 1Hz data (Max 10,000 rows) |
| **30 Min – 7 Days** | `historian.historian` | Dynamic `time_bucket()` aggregation |
| **> 7 Days** | `historian.historian_hourly` | Pre-calculated hourly summaries |

---

## 6. Intelligence: Dynamic Resolution
Regardless of the time range selected, the system ensures the frontend remains snappy by enforcing the **500-Point Rule**.

*   **Implementation:** The backend calculates a dynamic `time_bucket` size based on the requested duration (`Duration / 500`).
*   **Why:** Whether the range is 1 hour or 1 year, the API performs server-side aggregation to return exactly 500 data points to the frontend.
*   **Result:** This keeps the dashboard snappy, prevents "squashed" charts, and ensures the browser is never overwhelmed by excessive data points.

---

## 7. Database Schema

### `historian.tag_lookup` — Tag Registry
```sql
CREATE TABLE historian.tag_lookup (
    id         SERIAL PRIMARY KEY,
    tag        TEXT NOT NULL UNIQUE,   -- e.g., "A25_Power"
    datatype   TEXT NOT NULL,          -- "float", "int", "bool"
    is_active  BOOLEAN DEFAULT TRUE    -- Controls polling status
);
```

### `historian.historian` — Raw Time-Series Data
```sql
CREATE TABLE historian.historian (
    tag_id      INTEGER REFERENCES historian.tag_lookup(id),
    value_float NUMERIC,
    value_int   INTEGER,
    value_bool  BOOLEAN,
    ts          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- TimescaleDB hypertable (partitioned by ts automatically)
SELECT create_hypertable('historian.historian', 'ts');
```

---

## 8. Data Retention (Future Phases)
While the Tiered Strategy has stabilized the current infrastructure, the following features are planned for future optimization:

*   **Native Compression:** Enable TimescaleDB native columnar compression on chunks older than 7 days. This is expected to reduce storage footprint by an additional **90%**.
*   **Automated Downsampling:** Move from manual summary tables to TimescaleDB **Continuous Aggregates**, which automatically refresh summaries as new data arrives.
*   **Off-site Cold Storage:** Automated export of purged monthly raw data to AWS S3 or a local NAS for permanent "Cold" archiving in CSV format.

---

## 9. Implementation Details

### Historian Worker
**File:** `backend/services/historian_worker.py`
The worker runs as a background task. It drains the queue every 2 seconds or whenever 500 items are reached. It uses the `datatype` from the registry to determine which column (`value_float`, `value_int`, or `value_bool`) to populate during the batch insert.

### Connection Pooling
**File:** `backend/core/database.py`
Connections are managed via `ThreadedConnectionPool`. This allows the background poller, the historian worker, and multiple concurrent API users to share a fixed set of database connections efficiently.