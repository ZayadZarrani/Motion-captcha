# crates/platform/src/lib.rs

Exposes one function that returns the platform routes, given the shared state.

| Route | Purpose |
|---|---|
| `GET /dashboard`, `/dashboard/login`, `/dashboard/signup` | Pages |
| `GET /dashboard/sites/{id}` | One site: keys, domains, usage chart |
| `POST /v1/account/signup` | Create account |
| `POST /v1/account/login` / `logout` | Session |
| `GET /v1/account/sites` | List the owner's sites |
| `POST /v1/account/sites` | Add a site |
| `PATCH /v1/account/sites/{id}` | Change name, domains, testing mode, enabled |
| `POST /v1/account/sites/{id}/rotate-secret` | New secret key, old one stops |
| `DELETE /v1/account/sites/{id}` | Remove a site |
| `GET /v1/account/sites/{id}/usage?days=30` | Daily counters |

Every `/v1/account` route needs a valid session and only touches sites owned by that
account. Every change is written to the audit log.
