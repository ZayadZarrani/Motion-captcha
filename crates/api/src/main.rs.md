# crates/api/src/main.rs

## Start-up, in order

1. Read settings (`config.rs.md`). Stop with a clear message if a required value is
   missing or invalid.
2. Turn on structured logging (JSON lines). Never log answers, tokens or secrets.
3. Connect to PostgreSQL and run pending migrations from `db/migrations`.
4. Connect to Redis, or create the in-memory store when `STORE=memory`.
5. Build the shared state: settings, database pool, store, signing key, engine
   defaults.
6. Build the router:
   - `GET  /v1/challenge` → `routes/challenge`
   - `POST /v1/answer` → `routes/answer`
   - `POST /v1/siteverify` → `routes/siteverify`
   - `GET  /widget.js` → `routes/widget`
   - `GET  /health` → `routes/health`
   - everything under `/dashboard` and `/v1/account` → `crates/platform`
7. Add middle layers: request id, request size limit 16 KB, timeout 10 s, CORS for
   the two visitor routes only (origin decided per site, see `origin.rs.md`).
8. Listen on `BIND_ADDR`. On a stop signal, stop taking new requests and finish the
   running ones within 10 seconds.

## Work that does not block requests

Challenge rendering is CPU work (about a few milliseconds). Run it on the blocking
thread pool so it never stalls the async workers.
