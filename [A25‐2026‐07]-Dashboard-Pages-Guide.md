`[A25-2026-07] Dashboard Pages Guide` | Author: `Jaspher Galvez` | Last Updated: April 2026

---

## Purpose

This article describes each page in the A25 SCADA dashboard — what it shows, who can
access it, and how its components work.

---

## Page Summary

| Page | Route | Min Role | Purpose |
|---|---|---|---|
| Login | `/login` | Public | Authenticate |
| Home | `/` | Any | Primary operational view |
| Operational Details | `/operational-details` | Any | Historical trending |
| Engineering Dashboard | `/engineering-dashboard` | Engineer | Detailed sensor view |
| Engineering | `/engineering` | Engineer | System configuration and admin |
| Sensor Wall | `/sensor-wall` | Any | Full-screen telemetry display |

---

## Login Page

**Route:** `/login`
**Auth:** Public

Simple login form. Submits credentials to `POST /token`. On success, stores the JWT and
role in `AuthContext` and redirects to the Home page. On failure, displays an error message.

---

## Home Page

**Route:** `/`
**Min Role:** Any

The primary operational dashboard. Designed to give operators a clear, at-a-glance view
of the flywheel's current state.

### Layout
- **Left:** Key operational metrics (power output/input, rotational speed, state of charge,
  cycle count, runtime)
- **Centre:** Animated flywheel SVG — rotates at a speed proportional to the live speed tag;
  status ring changes colour based on operational state
- **Right:** Commands sidebar (Engineer/Admin only — buttons are hidden for Operator role)
- **Header:** PLC connection indicator, DB connection indicator, last-updated timestamp

### Commands Sidebar
Displays the following command buttons (visible to Engineer and Admin only):
- **Startup** — Initiates flywheel startup sequence
- **Shutdown** — Initiates flywheel shutdown sequence
- **Charge** — Begins charging the flywheel from the grid
- **Discharge** — Begins discharging energy from the flywheel

Each button triggers `POST /api/write-tag` with the corresponding command tag.
A confirmation prompt is shown before execution.

### Connection Status
The header shows real-time connection health:
- **PLC Status:** Connected / Disconnected (from `liveData.status`)
- **DB Status:** Connected / Disconnected (from `liveData.db_connected`)
- If disconnected, the relevant indicator turns red

---

## Operational Details Page

**Route:** `/operational-details`
**Min Role:** Any

Historical trending page with multiple configurable charts. Designed for detailed
post-event analysis and trend monitoring.

### Charts
Six pre-configured chart groups:

| Chart | Tags Included |
|---|---|
| Power | Active power (kW), reactive power |
| Vibration | Vibration sensor channels |
| Temperature | All temperature sensors (TT tags) |
| Electromagnetic | EM-related measurements |
| Pressure | Pressure sensor channels |
| Custom | User-configurable |

### Per-Chart Controls
Each chart has independent controls:
- **Pen selector:** Show/hide individual tags (lines) on the chart
- **Time range:** 1h, 24h, 7d, 1 month, YTD, All

### User Preferences
Chart configurations (visible pens, selected time ranges) are persisted to the database
per user via `GET/PUT /api/user/prefs`. When a user returns to this page, their previous
configuration is restored automatically.

### Data Caching
Historical data is cached client-side using the `useHistoricalData` hook's LRU cache.
Switching time ranges or navigating away and returning will not re-fetch data that is
already cached.

---

## Engineering Dashboard Page

**Route:** `/engineering-dashboard`
**Min Role:** Engineer

A more detailed variant of the Home page, aimed at engineers who need to see all sensor
readings simultaneously.

### Layout
- Same animated flywheel visual as the Home page
- **Engineering Sidebar** — expanded telemetry panel showing all active tag values grouped
  by category (temperatures, pressures, VFD parameters, electromagnetic readings, etc.)
- Live update every 1 second via `SystemStatusContext`

---

## Engineering Page (Configuration)

**Route:** `/engineering`
**Min Role:** Engineer

The system configuration and administration hub. Contains four panels:

### 1. Tag Browser
Connects to `/api/plc-browse` to fetch the full tag tree from the PLC. Renders as an
expandable tree view, allowing engineers to discover available tags.

**To add a tag to polling:**
1. Expand the tag tree to find the desired tag
2. Click "Add" next to the tag
3. Select the correct datatype
4. The tag is added to the database and the poller picks it up on the next cycle

### 2. Tag Manager
Displays all tags currently in the database.
- **Enable/Disable** a tag (active tags are polled; inactive tags are not, but their history is preserved)
- **Delete** a tag (Admin only — permanently removes the tag and its history)

### 3. User Manager (Admin only)
Full user account management:
- View all user accounts with their role and active status
- Create new users
- Edit role, active status, and password of existing users
- Delete users

### 4. Export Controls
Allows export of historical data to CSV for offline analysis. Supports tag selection
and date range selection.

---

## Sensor Wall Page

**Route:** `/sensor-wall`
**Min Role:** Any

A full-screen, high-density display of all live tag values, designed to be shown on a
dedicated monitor in a control room or workspace.

Uses `LiveSensorTable` to display all active tags and their current values in a table
format. Updates every 1 second via `SystemStatusContext`.

Can be opened in a separate browser window/display via the **PopoutWindow** utility,
allowing the sensor wall to sit on a secondary screen while the operator uses the main
dashboard on a primary screen.