# VEYLORA-ADMIN — Admin Dashboard (Staging)

This folder is a staging location for the future independent VEYLORA-ADMIN
GitHub repository. It contains all admin dashboard frontend code separated
from the public VEYLORA website.

## Directory Structure

```text
admin-separate/
├── frontend/
│   ├── index.html          # Auto-redirect (login or dashboard)
│   ├── login.html          # Admin login
│   ├── dashboard.html      # Overview stats
│   ├── products.html       # Product CRUD
│   ├── categories.html     # Category CRUD
│   ├── settings.html       # Site settings editor
│   └── src/
│       ├── css/            # Stylesheets
│       ├── js/
│       │   ├── api.js      # API fetch wrapper (JWT + CSRF)
│       │   ├── auth.js     # Auth helpers (requireAuth, logout)
│       │   └── config.js   # Runtime config (API base URL)
│       ├── components/     # Admin UI components (reserved)
│       └── assets/         # Admin assets (reserved)
├── backend/
│   └── README.md           # Documents shared backend dependency
├── docs/
│   └── README.md           # Admin documentation
└── README.md
```

## Backend Dependency

The admin dashboard calls the VEYLORA backend API (hosted separately in the
`backend/` directory of the VEYLORA website repository). The backend is
shared between the public website and the admin dashboard.

Admin-only endpoints (require JWT authentication):
- `POST /api/auth/login` — Admin login
- `GET /api/auth/me` — Verify admin token
- `POST/PUT/DELETE /api/categories` — Category CRUD
- `POST/PUT/DELETE /api/products` — Product CRUD
- `PUT /api/settings/:key` — Update site setting

## Configuration

Set `API_BASE` in `frontend/src/js/config.js` or via the `data-api-base`
attribute on the script tag:

```html
<script src="src/js/config.js" data-api-base="https://api.veylora.example.com"></script>
```

## Local Development

1. Start the VEYLORA backend API (see `backend/README.md`)
2. Open `frontend/login.html` in a browser
3. Log in with admin credentials
4. The dashboard will call `API_BASE + /api/...` endpoints

## Future Independent Repository

This folder can be copied to a new `VEYLORA-ADMIN` GitHub repository and
deployed independently to Vercel. The backend API URL must be configured
via environment variables or the `data-api-base` attribute.
