# AG Electrical Website — v14 (Pro)

GitHub-ready **static** site for AG Electrical Services with role-based admin dashboard.

## Features
- Sticky transparent header with theme and logo
- **Admin login + role-based access (admin/staff)**
- **Clients module**: Add / Edit / Delete / Search / Sort / Counter / Export CSV / Print Table / Invoice modal
- **Persistent storage** via `localStorage`
- **Schedule module**: Add / Edit / Delete / Sort / Export CSV (Pending/In-Process/Successful)
- **Dashboard** with live stats (Clients + Schedule)
- **Chat**: Local-only message board for admin/staff (stored in `localStorage`)

## Pages
- `index.html` — Homepage
- `admin.html` — Login (Admin: `gerald` / `power2025` / role=`admin`; Staff: `staff` / `staff123` / role=`staff`)
- `dashboard.html` — Overview, requires login
- `client.html` — Client records
- `schedule.html` — Schedule & Calendar
- `chat.html` — Internal chat

## Notes
- Front-end only. No real backend/database. Data persists in the browser that created it via `localStorage`.
- For multi-user real sync, you'll need a backend later; this version is safe for GitHub Pages.
