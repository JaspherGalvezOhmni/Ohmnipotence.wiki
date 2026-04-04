`[A25-2026-05] Authentication & Role-Based Access Control` | Author: `Jaspher Galvez` | Last Updated: April 2026

---

## Purpose

This article documents how user authentication works in the A25 SCADA, the three user roles and what each can access, and how to manage user accounts.

---

## Authentication Mechanism

The SCADA uses **JWT (JSON Web Token)** authentication.

1. The user submits their username and password to `POST /token`.
2. The backend verifies the password against a **bcrypt hash** stored in the database.
3. If valid, a signed JWT token is returned (signed with `SECRET_KEY` from `.env`).
4. The frontend stores this token in `localStorage` and attaches it to every subsequent request via the `Authorization: Bearer <token>` header.
5. On each protected request, the backend verifies the token's signature and expiry.

**Token expiry:** 24 hours. On expiry, the Axios interceptor catches the `401` response and redirects the user to the login page automatically.

**Algorithm:** HS256 (HMAC-SHA256 symmetric signing)

---

## Password Storage

Passwords are never stored in plaintext. They are hashed using **bcrypt** (via `passlib`) before being written to `app.users.hashed_password`.

To generate a bcrypt hash manually (e.g. for initial setup or password reset via SQL):

```bash
python hash_password.py <password>
```
This prints an SQL `UPDATE` statement ready to paste into a database client.

---

## User Roles

There are three roles in the system:

### `operator`
Standard read-only access for day-to-day monitoring.

**Can:**
- Log in and view all dashboard pages
- View live tag values
- View historical trend charts
- View operational details and sensor wall

**Cannot:**
- Add, edit, or delete tags
- Browse the PLC tag tree
- Send any commands to the PLC
- Access the Engineering configuration page
- Manage user accounts

### `engineer`
Extended access for configuration and operational control.

**Can do everything an operator can, plus:**
- View the Engineering Dashboard and Engineering configuration page
- Browse the PLC tag tree
- Add, enable, disable, and manage tags
- Send operational commands (Charge, Discharge, Startup, Shutdown)
- Write to whitelisted PLC tags via `/api/write-tag`

**Cannot:**
- Create, edit, or delete user accounts

### `admin`
Full system access.

**Can do everything an engineer can, plus:**
- Create new user accounts
- Edit existing user roles, active status, and passwords
- Delete user accounts
- Delete tags

---

## Role Enforcement

Role enforcement happens in two places:

1. **Backend (Authoritative):**
   Each API route declares its minimum required role using a FastAPI dependency. The backend verifies the JWT claim on every request — the frontend role display is cosmetic only and cannot be spoofed to gain access.

2. **Frontend (UX):**
   UI elements (navigation items, buttons, page routes) are shown or hidden based on the role returned at login. `ProtectedRoute` components in React Router block navigation to pages the current role cannot access.

---

## Managing Users

User management is available in the UI under **Engineering > User Management** (Admin only) or via the API directly.

### Creating a User (UI)
1. Log in as an Admin.
2. Navigate to **Engineering > User Management**.
3. Click "Add User", fill in username, password, and role.
4. The new user can log in immediately.

### Creating a User (API)
```bash
curl -X POST http://100.120.244.110/api/admin/users \
  -H "Authorization: Bearer <admin_token>" \
  -H "Content-Type: application/json" \
  -d '{"username": "newuser", "password": "pass", "role": "operator", "is_active": true}'
```

### Disabling a User
Set `is_active: false` via the UI or `PUT /api/admin/users/{username}`. Disabled users cannot log in, but their account and history are preserved.

### Resetting a Password
Update via the UI or API, or use `hash_password.py` and update the DB directly if the admin account itself is locked out.

---

## API Key Access

In addition to JWT, the API supports an `x-api-key` header for script-based access (e.g. automated exports, monitoring scripts). The key is set in `.env` as `API_KEY`.

```bash
curl http://100.120.244.110/api/live-data \
  -H "x-api-key: <API_KEY>"
```

This bypasses JWT login but provides the same access level as an authenticated user. Keep the API key confidential.