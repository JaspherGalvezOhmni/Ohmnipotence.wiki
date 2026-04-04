`Deployment Guide` | Status: ✅ `[CURRENT]` | Last Updated: April 2026

---

## Overview

The A25 SCADA runs as two Docker containers (backend and frontend) on a Raspberry Pi, managed by Docker Compose. This guide covers first-time setup from scratch.

---

## Prerequisites

- **Hardware:** Raspberry Pi (tested on ARMv7 / Pi 4 / Pi 5)
- **Software:** Docker and Docker Compose installed
- **Network:** Tailscale installed and joined to the Ohmni tailnet
- **Database:** Access to the PostgreSQL + TimescaleDB instance (via Tailscale IP)
- **PLC:** Network access to the Allen-Bradley PLC (local subnet)

---

## 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

## 2. Install Docker Compose

```bash
sudo apt-get install -y docker-compose-plugin
docker compose version   # Verify installation
```

## 3. Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Follow the authentication link to join the Ohmni tailnet. Once connected, confirm the Pi is reachable from other Tailscale devices.

## 4. Clone the Repository

```bash
git clone https://github.com/JaspherGalvezOhmni/A25_ScadaSystem.git
cd A25_ScadaSystem
```

## 5. Configure the Environment File
Copy the example and fill in your specific site values:

```bash
cp .env.example .env
nano .env
```

### .env Variables

| Variable | Description | Example |
| :--- | :--- | :--- |
| **PLC_IP** | IP address of the Allen-Bradley PLC on the local network | `192.168.2.30` |
| **DB_HOST** | PostgreSQL host (Tailscale IP of the database server) | `100.x.x.x` |
| **DB_PORT** | PostgreSQL port | `5432` |
| **DB_NAME** | Database name | `a25_scada` |
| **DB_USER** | Database username | `scada_user` |
| **DB_PASSWORD** | Database password | `<password>` |
| **SECRET_KEY** | JWT signing key — must be a long random hex string | `abc123...` |
| **API_KEY** | API key for script-based access | `<random string>` |
| **OPCUA_SERVER_URL**| OPC-UA endpoint (reserved for future use) | `opc.tcp://...` |

To generate a secure **SECRET_KEY**:
```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

## 6. Set Up the Database
The PostgreSQL database must already exist with the **TimescaleDB** extension enabled. Run the following SQL commands to initialize the schema:

```sql
-- Enable TimescaleDB
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- Create schemas
CREATE SCHEMA IF NOT EXISTS historian;
CREATE SCHEMA IF NOT EXISTS app;

-- Tag registry
CREATE TABLE historian.tag_lookup (
    id        SERIAL PRIMARY KEY,
    tag       TEXT NOT NULL UNIQUE,
    datatype  TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);

-- Raw time-series data
CREATE TABLE historian.historian (
    tag_id      INTEGER REFERENCES historian.tag_lookup(id),
    value_float NUMERIC,
    value_int   INTEGER,
    value_bool  BOOLEAN,
    ts          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
SELECT create_hypertable('historian.historian', 'ts');

-- Hourly aggregates
CREATE TABLE historian.historian_hourly (
    tag_id    INTEGER REFERENCES historian.tag_lookup(id),
    bucket    TIMESTAMPTZ NOT NULL,
    max_float NUMERIC,
    max_int   INTEGER,
    max_bool  BOOLEAN
);

-- User accounts
CREATE TABLE app.users (
    username        TEXT PRIMARY KEY,
    hashed_password TEXT NOT NULL,
    role            TEXT NOT NULL,
    is_active       BOOLEAN DEFAULT TRUE,
    ui_prefs        JSONB DEFAULT '{}'::jsonb
);
```

### Create Initial Admin User
Generate a bcrypt hash for the admin password:
```bash
python hash_password.py yourpassword
```
Copy the printed SQL statement and run it against the database to create the master admin user.

## 7. Build and Start Containers

```bash
docker compose up -d --build
```
This builds both images and starts the containers in the background.

**Check status:**
```bash
docker compose ps
docker compose logs -f backend     # Stream backend logs
docker compose logs -f frontend    # Stream frontend logs
```

## 8. Verify the System
1. Open a browser on a device connected to the same **Tailscale** network.
2. Navigate to `http://100.120.244.110` (or the Pi's specific Tailscale IP).
3. Log in with the **admin** credentials.
4. Check that the PLC connection indicator shows **"Connected"**.
5. Navigate to **Engineering > Tag Manager** and confirm tags are listed.
6. Check the **Home** page to ensure live tag values are updating every second.

---

## Updating the Application

```bash
git pull
docker compose up -d --build
```
Docker Compose will rebuild only the changed layers and restart the updated containers.

---

## Useful Commands

| Task | Command |
| :--- | :--- |
| **Start containers** | `docker compose up -d` |
| **Stop containers** | `docker compose down` |
| **View backend logs** | `docker compose logs -f backend` |
| **View frontend logs** | `docker compose logs -f frontend` |
| **Restart backend** | `docker compose restart backend` |
| **Rebuild and restart all**| `docker compose up -d --build` |
| **Open a shell in backend**| `docker compose exec backend bash` |

---

## Tailscale Connectivity
The system relies on Tailscale for:
- **Browser access:** The Pi is only on the tailnet, not the public internet.
- **Database connection:** PostgreSQL is accessed via the DB server's Tailscale IP.

If the dashboard is unreachable:
1. Is your viewing device connected to the Tailscale network?
2. Is the Pi's Tailscale connection active? (`tailscale status` on the Pi)
3. Are the Pi's Docker containers running? (`docker compose ps`)

---

## Troubleshooting

### PLC shows "Disconnected"
- Confirm the `PLC_IP` in `.env` is correct.
- Confirm the Pi has network access to the PLC (try `ping <PLC_IP>` from the Pi).
- Check backend logs: `docker compose logs -f backend`.

### Database connection errors
- Confirm the `DB_HOST` Tailscale IP is correct in `.env`.
- Confirm the Tailscale connection on the Pi is active.
- Confirm the DB credentials and database name are correct.

### Frontend not loading
- Check: `docker compose ps` — is the frontend container running?
- Check: `docker compose logs frontend`.
- Try clearing browser cache and reloading.