# crates/api

The public HTTP service and the binary that runs in production. It serves the
challenge flow for visitors, the verify endpoint for websites, the widget script, and
mounts the platform routes from `crates/platform`.

The contract seen from outside (fields, status codes, error codes) is in
[../../docs/API.md](../../docs/API.md). The files here describe how the server does it.

| File | Job |
|---|---|
| `src/main.rs.md` | Start-up, router, shared state, shutdown |
| `src/config.rs.md` | Settings read from the environment |
| `src/routes/challenge.rs.md` | Hand out a challenge |
| `src/routes/answer.rs.md` | Check an answer, issue a token |
| `src/routes/siteverify.rs.md` | Let a website verify a token with its secret |
| `src/routes/widget.rs.md` | Serve the widget script |
| `src/routes/health.rs.md` | Health check for the load balancer |
| `src/token.rs.md` | Signed one-time tokens |
| `src/store.rs.md` | Live challenges, used tokens, counters (Redis or memory) |
| `src/ratelimit.rs.md` | Limits per IP and per site |
| `src/origin.rs.md` | Checks that a challenge is requested from an allowed domain |
| `src/client_ip.rs.md` | Finds the visitor's real IP behind a proxy |
