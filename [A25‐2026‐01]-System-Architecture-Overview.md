`[A25-2026-01] System Architecture Overview`
Author: `Jaspher Galvez` | Last Updated: April 2026

---

## Purpose

This article provides a high-level technical overview of the A25 SCADA system — how the major components fit together, how data flows end-to-end, and the rationale behind the key architectural decisions made during Phase 1 development.

---

## System Summary

The A25 SCADA is a web-based industrial monitoring and control system. Its job is to:

1. Continuously read real-time data from an Allen-Bradley PLC controlling the A25 Flywheel Energy Storage System
2. Persist that data to a time-series database
3. Serve it to operators and engineers via a live web dashboard
4. Allow authorised users to send control commands back to the PLC

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Raspberry Pi Host                         │
│                      (Docker Compose)                            │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │               Backend Container (FastAPI)                │   │
│   │                                                          │   │
│   │   ┌─────────────┐    ┌────────────────┐                 │   │
│   │   │  PLC Poller │───▶│ In-Memory State│                 │   │
│   │   │  Thread     │    │ (live tag vals)│                 │   │
│   │   │  (1 Hz)     │    └────────┬───────┘                 │   │
│   │   └──────┬──────┘             │                         │   │
│   │          │                    ▼                         │   │
│   │          │           ┌────────────────┐                 │   │
│   │          └──────────▶│ Historian Queue│                 │   │
│   │                      └────────┬───────┘                 │   │
│   │                               │                         │   │
│   │                      ┌────────▼───────┐                 │   │
│   │                      │Historian Worker│                 │   │
│   │                      │  (async task)  │                 │   │
│   │                      └────────┬───────┘                 │   │
│   │                               │                         │   │
│   │               ┌───────────────▼───────────────┐         │   │
│   │               │       REST API (FastAPI)       │         │   │
│   │               │  /api/live-data                │         │   │
│   │               │  /api/historian                │         │   │
│   │               │  /api/tags   /api/write-tag    │         │   │
│   │               │  /token      /api/admin/users  │         │   │
│   │               └───────────────────────────────┘         │   │
│   └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │              Frontend Container (Nginx)                  │   │
│   │                                                          │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │               React SPA (Vite Build)            │   │   │
│   │   │  - Polls /api/live-data every 1 second          │   │   │
│   │   │  - Queries /api/historian for charts            │   │   │
│   │   │  - Sends commands via /api/write-tag            │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                          │   │
│   │   Nginx: serves static files, proxies /api/ → backend   │   │
│   └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
         │                                     │
         │ EtherNet/IP (PyLogix)               │ PostgreSQL (TCP)
         ▼                                     ▼
┌─────────────────┐               ┌──────────────────────────┐
│  Allen-Bradley  │               │  PostgreSQL + TimescaleDB │
│     PLC         │               │  (Remote, via Tailscale)  │
│  (A25 Flywheel) │               │                          │
└─────────────────┘               └──────────────────────────┘
```

---

## Component Breakdown

### 1. PLC (Data Source)

The Allen-Bradley PLC is the authoritative source of truth for all physical measurements and system state. It exposes tags (named variables) that the SCADA reads via EtherNet/IP.

- **Protocol:** EtherNet/IP (Allen-Bradley)
- **Library:** PyLogix (Python)
- **Access:** Read-only for most tags; a small whitelist of command tags can be written

See [A25-2026-02 — PLC Integration](https://github.com/JaspherGalvezOhmni/Ohmnipotence/wiki/%5BA25‐2026‐02%5D-PLC-Integration) for details.

---

### 2. Backend Container

A Python FastAPI application that runs three concurrent workers:

| Worker | Type | Responsibility |
|---|---|---|
| PLC Poller | OS Thread (blocking) | Reads all active tags from the PLC every 1 second |
| Historian Worker | Async Task (asyncio) | Drains the historian queue and writes batches to PostgreSQL |
| REST API | Async (uvicorn) | Handles all HTTP requests from the frontend |

**Why a separate thread for PLC polling?**
PyLogix is a synchronous, blocking I/O library. Running it in the asyncio event loop would block all API responses. A dedicated OS thread keeps the event loop free.

**Why a queue between the poller and the historian?**
Decoupling. If the database is slow or temporarily unavailable, the poller keeps running and the queue absorbs the backlog. Neither system blocks the other.

---

### 3. In-Memory State

The PLC Poller writes every tag value into a thread-safe in-memory dictionary (`global_state`). This is what the `/api/live-data` endpoint reads — no database query required for live data. This is how the dashboard can refresh every 1 second without overwhelming the database.

---

### 4. PostgreSQL + TimescaleDB (Data Store)

All historical data is persisted to a PostgreSQL database extended with TimescaleDB (a time-series optimisation layer). The database is hosted externally and accessed via Tailscale VPN.

- Raw data is stored at 1-second resolution in `historian.historian`
- Pre-aggregated hourly summaries are maintained in `historian.historian_hourly`
- Tag metadata (name, datatype, active status) lives in `historian.tag_lookup`
- User accounts are stored in `app.users`

See [A25-2026-03 — Data Pipeline & Historian](https://github.com/JaspherGalvezOhmni/Ohmnipotence/wiki/%5BA25‐2026‐03%5D-Data-Pipeline-&-Historian) for details.

---

### 5. Frontend Container

A React single-page application (SPA) built with Vite and served by Nginx. Nginx also acts as a reverse proxy — API requests from the browser that start with `/api/` are forwarded to the backend container. This means the browser only ever talks to one host.

- **Live data:** Polls `/api/live-data` every 1 second via a React Context
- **Historical data:** Fetches from `/api/historian` with LRU caching to avoid redundant requests
- **Authentication:** JWT stored in localStorage, appended to every request by an Axios interceptor

See [A25-2026-06 — Frontend Architecture](https://github.com/JaspherGalvezOhmni/Ohmnipotence/wiki/%5BA25‐2026‐06%5D-Frontend-Architecture) for details.

---

## Data Flow: Read Path (Live)

```
PLC Hardware
    │  EtherNet/IP read every 1s
    ▼
PLC Poller Thread
    │  Writes {tag: value} pairs
    ▼
global_state (in-memory dict)
    │  HTTP GET /api/live-data (every 1s)
    ▼
FastAPI REST API
    │  JSON response
    ▼
React SystemStatusContext
    │  Re-renders subscribed components
    ▼
Dashboard UI (live values)
```

---

## Data Flow: Write Path (Commands)

```
Operator clicks command button (e.g. "Charge")
    │  HTTP POST /api/write-tag  {tag_name: "A25_CMD_Charge", value: 1}
    ▼
FastAPI (checks auth role + whitelist)
    │  Calls PyLogix Write()
    ▼
PLC Hardware
```

---

## Data Flow: Historical Query

```
User opens Operational Details page (selects time range)
    │  HTTP GET /api/historian?tag_id=X&start=...&end=...
    ▼
FastAPI Historian Router
    │  Selects query strategy based on time range:
    │  < 30 min  → raw data (historian.historian)
    │  30m – 7d  → time_bucket() aggregation
    │  > 7d      → pre-aggregated hourly table
    ▼
PostgreSQL + TimescaleDB
    │  JSON array of {ts, value} points
    ▼
React HistorianChart (Chart.js line chart)
```

---

## Deployment Topology

```
Internet / Tailscale VPN
       │
       ▼
Raspberry Pi (100.120.244.110 on Tailscale)
       │
       ├── Port 80 → Frontend Container (Nginx)
       │       └── Proxies /api/* → Backend Container
       │
       └── Backend Container (port 8000, internal only)
               ├── Connects to PLC (local network)
               └── Connects to PostgreSQL (Tailscale IP)
```

The Raspberry Pi is only accessible via Tailscale VPN, providing network-level isolation from the public internet.

---

## Technology Stack Summary

| Layer | Technology | Version |
|---|---|---|
| PLC Protocol | EtherNet/IP via PyLogix | Latest |
| Backend Framework | FastAPI + Uvicorn | 0.121.2 |
| Backend Language | Python | 3.11 |
| Database | PostgreSQL + TimescaleDB | — |
| Database Driver | psycopg2 | — |
| Authentication | JWT (HS256) + bcrypt | — |
| Frontend Framework | React | 19 |
| Frontend Build | Vite | — |
| Frontend Charting | Chart.js | — |
| Web Server | Nginx (Alpine) | — |
| Container Runtime | Docker Compose | — |
| Host Platform | Raspberry Pi (ARM) | — |
| VPN | Tailscale | — |

---

## Key Architectural Decisions

| Decision | Rationale |
|---|---|
| Thread for PLC polling, async for everything else | PyLogix is synchronous blocking I/O — it can't run in the asyncio event loop |
| Queue between poller and historian | Decouples data acquisition from persistence; absorbs DB slowness |
| In-memory live state | Avoids DB queries for every 1-second refresh across all connected clients |
| TimescaleDB for storage | Built-in time_bucket() aggregation and hypertable partitioning — no need to build query tiers from scratch |
| Tiered query strategy | Raw data at 1Hz is too dense for long time ranges; aggregation reduces data volume while preserving trends |
| Nginx reverse proxy | Single origin for browser requests; no CORS issues; clean separation of static/API concerns |
| Tailscale for remote access | Zero-config VPN; avoids exposing the Pi directly to the internet |
