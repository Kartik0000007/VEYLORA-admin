# VEYLORA-ADMIN — Backend Dependency

The admin dashboard does not have its own backend. It calls the shared VEYLORA
backend API located in the `backend/` directory of the VEYLORA website
repository.

## Shared Endpoints Used by Admin

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/auth/login` | POST | No | Admin login (returns session cookie) |
| `/api/auth/me` | GET | Yes (cookie) | Verify admin session |
| `/api/auth/logout` | POST | Yes (cookie) | Admin logout |
| `/api/categories` | GET/POST | Yes (cookie) | List / Create categories |
| `/api/categories/:id` | PUT/DELETE | Yes (cookie) | Update / Delete category |
| `/api/products` | GET/POST | Yes (cookie) | List / Create products |
| `/api/products/:id` | PUT/DELETE | Yes (cookie) | Update / Delete product |
| `/api/settings/:key` | PUT | Yes (cookie) | Update site setting |

## Authentication

The admin dashboard uses HttpOnly cookie-based authentication with
double-submit CSRF protection. No tokens are stored in localStorage.

## CORS

The backend must allow the admin dashboard's origin via the `CORS_ORIGIN`
environment variable.
