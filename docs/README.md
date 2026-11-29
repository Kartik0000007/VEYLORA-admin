# VEYLORA-ADMIN — Documentation

## Overview

Admin dashboard for managing VEYLORA products, categories, and site settings.
Authenticates against the shared VEYLORA backend API.

## Pages

| File | Description |
|---|---|
| `frontend/index.html` | Auto-redirect to login or dashboard |
| `frontend/login.html` | Admin username/password login |
| `frontend/dashboard.html` | Overview statistics |
| `frontend/products.html` | Product list + add/edit/delete |
| `frontend/categories.html` | Category list + add/edit/delete |
| `frontend/settings.html` | Site settings editor |

## JavaScript Modules

| File | Description |
|---|---|
| `frontend/src/js/config.js` | Runtime config (API_BASE, cookie names) |
| `frontend/src/js/api.js` | Fetch wrapper with JWT + CSRF support |
| `frontend/src/js/auth.js` | `requireAuth`, `checkAuth`, `logout` helpers |

## Backend

See `backend/README.md` for the shared API documentation.
