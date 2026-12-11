# crates/api/src/store.rs

Short-lived data. Everything here expires on its own; losing it only means visitors
get a new challenge.

## What is stored

| Key | Value | Expiry |
|---|---|---|
| challenge id | answer, site id, hostname, issue time | `CHALLENGE_TTL_SECONDS` |
| used token nonce | nothing (presence only) | until the token expiry |
| IP request counter | count of challenges in the current minute | 60 s |
| IP failure counter | count of wrong answers | 10 minutes |
| IP block flag | nothing | `BLOCK_MINUTES` |
| site daily counters | served, solved, failed, verified | flushed to PostgreSQL every minute |

## Two back ends, one interface

- **Redis** for production and for more than one server. "Take and delete" uses one
  atomic command; "mark token used" uses set-if-absent with expiry.
- **Memory** for a single small server: a concurrent map with a sweep every 30 s to
  drop expired entries. Data is lost on restart, which is fine.

The rest of the server only talks to the interface, never to Redis directly.
