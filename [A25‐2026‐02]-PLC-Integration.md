`[A25-2026-02] PLC Integration` Author: `Jaspher Galvez` | Last Updated: April 2026

---

## Purpose

This article documents how the A25 SCADA communicates with the Allen-Bradley PLC — the
protocol used, the polling architecture, connection lifecycle, tag management, and how
write commands are controlled safely.

---

## Overview

The PLC is the hardware interface to the A25 Flywheel. All physical measurements (speed,
power, temperature, pressure, etc.) are read from PLC tags. A subset of command tags can
be written by the SCADA to trigger operational states like Charge, Discharge, Startup,
and Shutdown.

---

## Protocol: EtherNet/IP

EtherNet/IP is the native communication protocol for Allen-Bradley (Rockwell Automation)
PLCs. It runs over standard TCP/IP, which means no special hardware or fieldbus adapters
are needed — the Pi connects to the PLC over the same Ethernet network.

**Library:** [PyLogix](https://github.com/dmroeder/pylogix) — a Python implementation of
the EtherNet/IP client protocol for Allen-Bradley controllers.

---

## PLC Poller Service

**File:** `backend/services/plc_poller.py`

The poller runs in a dedicated OS thread that starts when the FastAPI application boots.
It loops indefinitely until the application shuts down.

### Polling Loop (simplified)

On startup:
Load active tags from database into memory (global_state.tags_to_poll)
Connect PLC object, set IPAddress from PLC_IP env var

Each iteration (target: 1 second):
Acquire config_lock (prevents tag list changing mid-read)
Batch read all active tags via plc.Read(tag_names)
For each result:
If status OK:
Update global_state.live_data[tag_name] = value
Push (tag_id, value, timestamp) to historian_queue
If status error:
Log warning, skip that tag this cycle
Release lock
Sleep remainder of 1-second interval

On connection failure:
Log error
Wait 5 seconds
Retry connection



### Thread Safety

- `global_state.live_data` — a regular dict protected by a threading Lock
- `global_state.tags_to_poll` — a list protected by `config_lock` (same lock used when
  the API updates the tag list)
- `global_state.historian_queue` — a `queue.Queue` (thread-safe by design)

This means the REST API can add/remove tags while the poller is running without race conditions.

---

## Tag Management

Tags are stored in the `historian.tag_lookup` database table and loaded into memory at
startup. The REST API (`/api/tags`) allows Engineers and Admins to:

- **List** all configured tags
- **Add** a new tag (provide the exact PLC tag name and its datatype)
- **Enable/Disable** a tag (sets `is_active` flag; poller respects this immediately)
- **Delete** a tag

When the tag list changes via the API, the poller's in-memory list is updated on the next
cycle (protected by `config_lock`).

### Finding Tag Names

The `/api/plc-browse` endpoint (Engineer+ only) returns the full tag tree from the PLC.
This is surfaced in the UI as the **Tag Browser** widget on the Engineering page, which
lets you discover and add tags without needing to know exact names in advance.

### Supported Data Types

| PLC Datatype | Stored In |
|---|---|
| `int`, `dint`, `sint` | `value_int` (integer column) |
| `bool`, `boolean`, `bit` | `value_bool` (boolean column) |
| All others (real, float, etc.) | `value_float` (numeric column) |

---

## Write Commands

Writing to PLC tags is restricted to a hard-coded whitelist defined in
`backend/core/config.py`. Only tags on this list can be written, regardless of the
requester's role. This is a safety boundary — the whitelist must be intentionally edited
by a developer to add new writable tags.

### Current Writeable Tag Whitelist

| Tag | Purpose |
|---|---|
| `A25_SIM_Charge` | Simulation: charge command |
| `A25_SIM_Discharge` | Simulation: discharge command |
| `A25_SIM_Shutdown` | Simulation: shutdown command |
| `A25_SIM_Startup` | Simulation: startup command |
| `A25_CMD_Charge` | Live: charge command |
| `A25_CMD_Discharge` | Live: discharge command |
| `A25_CMD_Shutdown` | Live: shutdown command |
| `A25_CMD_Startup` | Live: startup command |
| `EM_SV` | Electromagnetic solenoid valve |
| `EM_ControlEnable` | Electromagnetic control enable |
| `VFD_AutoReturnEnable` | VFD auto return enable |
| `VFD_OFF1_CONTROL` | VFD OFF1 control |
| `VFD_RESET` | VFD reset |
| `VFD_OFF3_CONTROL` | VFD OFF3 control |

### Write Request Flow

POST /api/write-tag
Body: { "tag_name": "A25_CMD_Charge", "value": 1 }

FastAPI:
1. Verify JWT token is valid
2. Verify user role is Engineer or Admin
3. Check tag_name is in WRITEABLE_TAGS whitelist
4. Call plc.Write(tag_name, value) via PyLogix
5. Return success or error response



---

## Connection Lifecycle

| Phase | Behaviour |
|---|---|
| Startup | PLC object created, `IPAddress` set from `PLC_IP` env var |
| Normal operation | Connection kept open across polling cycles |
| Tag read failure | Individual tag error logged; polling continues for other tags |
| Connection failure | 5-second backoff, then reconnect attempt |
| Shutdown | `stop_event` set; poller thread exits cleanly |

---

## Configuration

Set in `.env` (see [Deployment Guide](https://github.com/JaspherGalvezOhmni/Ohmnipotence/wiki/A25-Scada-Deployment-Guide)):

PLC_IP=192.168.2.30



---

## Observability

- PLC connection status is reflected in the `/api/live-data` response:
  `{ "status": "connected" | "disconnected" | "no_tags_configured" }`
- The frontend shows a connection indicator in the header based on this status
- Poll errors are logged to stdout (visible in `docker compose logs backend`)