`A25 SCADA Operations Guide` | Status: ✅ `[CURRENT]` | Last Updated: April 2026

---

## Overview

This guide covers day-to-day use of the A25 SCADA dashboard — accessing the system,
navigating the interface, monitoring the flywheel, and performing common tasks.

---

## Accessing the Dashboard

**Requirement:** Your device must be connected to Tailscale (Ohmni tailnet).

1. Connect to Tailscale on your device
2. Open a browser and navigate to: `http://100.120.244.110`
3. Log in with your username and password

Contact Jaspher Galvez or Marcus Dudley if you need an account or have lost access.

---

## Understanding Your Role

Your role determines what you can see and do:

| Role | Can do |
|---|---|
| **Operator** | View dashboards, view live data, view historical charts |
| **Engineer** | All of the above + add/manage tags, send commands, access engineering pages |
| **Admin** | All of the above + manage user accounts |

---

## Home Page — Quick Reference

The Home page is the primary operational view.

| Indicator | What it shows |
|---|---|
| **Power** | Current power flow (positive = discharging, negative = charging) |
| **Speed** | Flywheel rotational speed (RPM) |
| **State of Charge** | Current energy level as a percentage |
| **Cycle Count** | Number of charge/discharge cycles completed |
| **Runtime** | Total operational runtime |
| **PLC Status** (header) | Green = PLC connected; Red = PLC disconnected |
| **DB Status** (header) | Green = database connected; Red = database disconnected |

The flywheel animation rotates proportionally to the live speed value.

---

## Sending Commands (Engineer/Admin only)

Commands are available in the right sidebar on the Home page.

> **Warning:** Commands are sent directly to the PLC and take effect immediately.
> Always confirm that the system is in the correct state before sending a command.

| Button | Effect |
|---|---|
| **Startup** | Initiates the flywheel startup sequence |
| **Shutdown** | Initiates the flywheel shutdown sequence |
| **Charge** | Begins charging the flywheel from the grid |
| **Discharge** | Begins discharging energy to the load |

A confirmation prompt will appear before any command is executed.

---

## Viewing Historical Trends

1. Navigate to **Operational Details** from the top menu
2. Each chart group shows a different set of measurements:
   - Power, Vibration, Temperature, Electromagnetic, Pressure, Custom
3. Use the **time range selector** on each chart to change the period (1h, 24h, 7d, 1mo, YTD, All)
4. Use the **pen selector** to show or hide individual tags on a chart
5. Your chart configurations are saved automatically per user

---

## Engineering Dashboard

Navigate to **Engineering Dashboard** (Engineer+ only) for a detailed view of all
sensor values simultaneously. Useful for commissioning, fault diagnosis, and monitoring
parameters not shown on the main Home page.

---

## Adding a New Tag to Polling (Engineer/Admin)

1. Navigate to **Engineering** from the top menu
2. Open the **Tag Browser** panel
3. Browse the PLC tag tree and find the tag you want
4. Click **Add** next to the tag and select its datatype
5. The tag will appear in the Tag Manager and begin being polled on the next cycle

---

## Enabling or Disabling a Tag (Engineer/Admin)

1. Navigate to **Engineering > Tag Manager**
2. Find the tag in the list
3. Toggle its active status
   - **Active:** Tag is polled every 1 second and data is written to the historian
   - **Inactive:** Tag is not polled; historical data is preserved

---

## Exporting Historical Data

1. Navigate to **Engineering > Export Controls**
2. Select the tags you want to export
3. Select the date range
4. Click Export — a CSV file will be downloaded

---

## Managing Users (Admin only)

1. Navigate to **Engineering > User Management**
2. From here you can:
   - **Create** a new user account
   - **Edit** a user's role, active status, or password
   - **Disable** a user (they can no longer log in; their data is preserved)
   - **Delete** a user account

---

## Connection Troubleshooting

### "PLC: Disconnected" shown in header
The backend cannot reach the PLC. This may be due to:
- PLC being powered off or restarting
- Network issue between the Pi and the PLC
- Check with an engineer — do not attempt commands while disconnected

### "DB: Disconnected" shown in header
The backend cannot reach the PostgreSQL database. Historical data queries will fail.
Live data display continues from the in-memory state.
Contact Jaspher Galvez or your system administrator.

### Dashboard not loading
- Confirm your device is connected to Tailscale
- Try: `http://100.120.244.110` — if the page doesn't load, the Pi may be offline
- Contact Jaspher Galvez or Marcus Dudley

---

## Contact & Support

| Person | Email |
|---|---|
| Jaspher Galvez (Project Lead R&D) | jaspher.galvez@ohmni.com.au |
| Marcus Dudley | marcus.dudley@ohmni.com.au |