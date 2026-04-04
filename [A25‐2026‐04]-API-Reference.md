`[A25-2026-04] API Reference` | Author: `Jaspher Galvez` | Last Updated: April 2026

---

## Overview

The A25 SCADA backend exposes a REST API built with FastAPI. All endpoints are served
from the same host as the frontend (port 80) via the Nginx reverse proxy, which forwards
`/api/*` and `/token` requests to the backend internally.

**Base URL (production):** `http://100.120.244.110` (Tailscale required)

**Interactive API docs (FastAPI built-in):**
- Swagger UI: `http://100.120.244.110/docs` (via proxy — may need direct backend port)

---

## Authentication

Most endpoints require a valid JWT bearer token. Tokens are obtained by posting
credentials to `/token`.

**Header format:**
`Authorization: Bearer <token>`

Tokens expire after **24 hours**. On expiry, the frontend automatically redirects to
the login page.

**Alternative (scripts):** An API key header is also supported:
`x-api-key: <API_KEY from .env>`

---

## Role Definitions

| Role | Permissions |
|---|---|
| `operator` | View live data, view historical data, view dashboard |
| `engineer` | All operator permissions + manage tags, browse PLC, send commands, view engineering pages |
| `admin` | All engineer permissions + manage user accounts |

---

## Endpoints

### Authentication

#### `POST /token`
Log in and receive a JWT token.

**Auth:** None

**Request body** (`application/x-www-form-urlencoded`):
`username=<username>&password=<password>`

**Response:**
```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "role": "engineer"
}
```

#### `GET /users/me`
Get the currently authenticated user's details.

**Auth:** JWT (any role)

**Response:**
```json
{
  "username": "jaspher",
  "role": "admin"
}
```

### Live Data

#### `GET /api/live-data`
Returns the current snapshot of all active tag values.

**Auth:** None (public endpoint — data only, no control)

**Response:**
```json
{
  "status": "connected",
  "db_connected": true,
  "ts": "2026-04-04T10:30:00Z",
  "tags": {
    "A25_Power": 5.2,
    "A25_Speed": 5000,
    "A25_Status": 4,
    "A25_SoC": 75.5,
    "TT001.Scaled": 45.3
  }
}
```

**Status values:**
- `"connected"` — PLC polling is active and returning data
- `"disconnected"` — PLC is unreachable
- `"no_tags_configured"` — No active tags in the database

### Tag Management

#### `GET /api/tags`
List all tags in the database.

**Auth:** Engineer+

**Response:**
```json
[
  { "id": 1, "tag": "A25_Power", "datatype": "float", "is_active": true },
  { "id": 2, "tag": "A25_Speed", "datatype": "int",   "is_active": true }
]
```

#### `POST /api/tags`
Add a new tag to the polling list.

**Auth:** Engineer+

**Request body:**
```json
{ "tag": "TT001.Scaled", "datatype": "float" }
```

#### `PUT /api/tags/{tag_id}`
Update a tag (e.g. enable or disable polling).

**Auth:** Engineer+

**Request body:**
```json
{ "is_active": false }
```

#### `DELETE /api/tags/{tag_id}`
Remove a tag from the database entirely.

**Auth:** Admin

#### `GET /api/plc-browse`
Returns the full tag tree from the PLC. Used by the Tag Browser widget in the UI.

**Auth:** Engineer+

**Response:**
```json
[
  { "TagName": "A25_Power", "DataType": "REAL" },
  { "TagName": "A25_Status", "DataType": "DINT" }
]
```

### Write Commands

#### `POST /api/write-tag`
Write a value to a whitelisted PLC tag.

**Auth:** Engineer+

**Request body:**
```json
{ "tag_name": "A25_CMD_Charge", "value": 1 }
```

**Response:**
```json
{ "status": "ok" }
```

**Error (tag not whitelisted):**
```json
{ "detail": "Tag not in writeable whitelist" }
```
*See [A25-2026-02 — PLC Integration](https://github.com/JaspherGalvezOhmni/Ohmnipotence/wiki/%5BA25‐2026‐02%5D-PLC-Integration) for the full whitelist.*

### Historian

#### `GET /api/historian`
Query historical data for a tag within a time range.

**Auth:** JWT (any role)

**Query parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tag_id` | integer | Yes | Tag ID from historian.tag_lookup |
| `start` | ISO 8601 datetime | Yes | Range start (UTC) |
| `end` | ISO 8601 datetime | Yes | Range end (UTC) |

**Example:**
`GET /api/historian?tag_id=1&start=2026-04-03T00:00:00Z&end=2026-04-04T00:00:00Z`

**Response:**
```json
[
  { "ts": "2026-04-03T00:05:00Z", "value": 5.1 },
  { "ts": "2026-04-03T00:10:00Z", "value": 5.3 }
]
```
*The query strategy (raw vs aggregated) is selected automatically based on the time range. See **A25-2026-03 — Data Pipeline**.*

### User Preferences

#### `GET /api/user/prefs`
Retrieve the current user's saved UI preferences (chart configs, time ranges, etc.).

**Auth:** JWT (any role)

**Response:**
```json
{ "prefs": { "chart_0_range": "24h", "chart_0_pens": ["A25_Power"] } }
```

#### `PUT /api/user/prefs`
Save updated UI preferences.

**Auth:** JWT (any role)

**Request body:**
```json
{ "prefs": { "chart_0_range": "7d" } }
```

### User Management (Admin only)

#### `GET /api/admin/users`
List all user accounts.

**Auth:** Admin

#### `POST /api/admin/users`
Create a new user account.

**Auth:** Admin

**Request body:**
```json
{
  "username": "newuser",
  "password": "securepass",
  "role": "operator",
  "is_active": true
}
```

#### `PUT /api/admin/users/{username}`
Update a user's role, active status, or password.

**Auth:** Admin

**Request body (all fields optional):**
```json
{
  "role": "engineer",
  "is_active": true,
  "password": "newpassword"
}
```

#### `DELETE /api/admin/users/{username}`
Delete a user account.

**Auth:** Admin

### Error Responses

| HTTP Status | Meaning |
|---|---|
| 401 Unauthorized | Missing or expired token |
| 403 Forbidden | Valid token but insufficient role |
| 404 Not Found | Resource does not exist |
| 422 Unprocessable Entity | Invalid request body or parameters |
| 500 Internal Server Error | Backend error (check logs) |