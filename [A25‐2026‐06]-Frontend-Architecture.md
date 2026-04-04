`[A25-2026-06] Frontend Architecture` | Author: `Jaspher Galvez` | Last Updated: April 2026

---

## 1. Purpose

This article documents the React frontend's architecture — how it is structured, how state is managed, how live data flows through the component tree, and the key patterns used throughout.

---

## 2. Tech Stack

| Tool | Purpose |
| :--- | :--- |
| **React 19** | UI framework |
| **Vite** | Build tool (dev server + production bundler) |
| **React Router v7** | Client-side routing (SPA navigation) |
| **Axios** | HTTP client (with request/response interceptors) |
| **Chart.js** | Line charting for historical trends and live streaming |
| **Nginx (Alpine)** | Serves the production build; reverse-proxies `/api/` to backend |

---

## 3. Directory Structure

```text
dashboard-ui/src/
├── pages/              # Top-level route components (one per page)
├── components/         # Reusable UI components
│   ├── admin/          # User and tag management panels
│   ├── telemetry/      # Live table and historical chart components
│   └── widgets/        # Tag browser widget
├── context/            # React Contexts (global state)
├── hooks/              # Custom React hooks
├── styles/             # CSS files (dark theme)
├── constants/          # Tag name mappings, colours, status codes
├── api.js              # Axios instance with interceptors
├── App.jsx             # Root component (router setup)
└── main.jsx            # React entry point
```

---

## 4. Authentication Flow

1.  **Login:** User submits login form (`LoginPage`) via `POST /token`.
2.  **Storage:** `AuthContext` receives `{ access_token, role }`, stores the token in `localStorage`, and sets the user state.
3.  **Injection:** Axios interceptor reads the token from `localStorage` and adds the `Authorization: Bearer <token>` header to every request.
4.  **Expiry:** On a `401 Unauthorized` response, the interceptor clears the token and redirects the user to `/login`.

All route protection is handled by `ProtectedRoute` — a wrapper component that checks the current auth state and role before rendering a page.

---

## 5. Global State: React Contexts

### `AuthContext`
**File:** `src/context/AuthContext.jsx`
Provides authentication state (`user`, `token`) and methods (`login`, `logout`). It is the central authority for user roles and session persistence.

### `SystemStatusContext`
**File:** `src/context/SystemStatusContext.jsx`
The live data hub. It runs a `setInterval` polling loop calling `/api/live-data` every **1 second** and distributes the results.
*   **Why Polling?** 1Hz polling was sufficient for Phase 1 requirements. WebSockets are a candidate upgrade for future phases to reduce overhead.

---

## 6. Live Data Flow

1.  **Heartbeat:** `SystemStatusContext` polls the API every 1s.
2.  **Distribution:** The response `{ tags: { "A25_Power": 5.2, ... } }` is updated in context.
3.  **Consumption:** Components (e.g., `HomePage`) use `useContext(SystemStatusContext)` to read specific tag values.
4.  **Sync:** Because all consumers share the same context, all live displays stay in sync with a single API call per second.

---

## 7. Historical Data: `useHistoricalData` Hook

**File:** `src/hooks/useHistoricalData.js`
This custom hook abstracts historian API calls and implements an **LRU (Least Recently Used) cache**.

*   **Cache Key:** `{ chartTitle, visibleTags, timeRange }`
*   **Behavior:** If a user switches views and returns to a previous chart/range, data is returned from the cache immediately without a network request. This is critical for the `Operational Details` page performance.

---

## 8. HTTP Client: Axios Instance
**File:** `src/api.js`
A pre-configured instance that handles global request/response logic:
*   **Request Interceptor:** Automatically injects the JWT token.
*   **Response Interceptor:** Automatically handles `401` errors by clearing local state and forcing a redirect to the login page.

---

## 9. Key Components

### `FlywheelVisual`
An animated SVG depicting the flywheel. It rotates at a rate derived from the live speed tag and includes status indicators for power state, SoC, and connection health.

### `CommandsSidebar`
Displays operational buttons (Charge, Discharge, Startup, Shutdown). Buttons are gated by role and include confirmation prompts before calling `POST /api/write-tag`.

### `HistorianChart`
A `Chart.js` wrapper for historical trends. Supports multiple pens (tags) with configurable visibility, multi-axis scaling, and dynamic time-range selection.

### `StreamingChart`
A `Chart.js` implementation that appends new live data points in real-time for short-duration live trend views.

---

## 10. Build & Serve

### Development
```bash
cd dashboard-ui
npm install
npm run dev     # Vite dev server on port 5173
```

### Production
The `Dockerfile.frontend` builds the Vite app and serves it via Nginx.
**Key `nginx.conf` rules:**
*   `location /api/ { proxy_pass http://backend:8000; }`
*   `location /token { proxy_pass http://backend:8000; }`
*   `location / { try_files $uri /index.html; }` — The SPA fallback that allows React Router to handle deep-linked paths.