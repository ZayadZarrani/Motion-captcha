# crates/api/src/config.rs

All settings come from environment variables.

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `BIND_ADDR` | no | `0.0.0.0:8787` | Address and port to listen on |
| `PUBLIC_URL` | yes | | Address visitors use, for example `https://captcha.example.com` |
| `DATABASE_URL` | yes | | PostgreSQL connection |
| `STORE` | no | `redis` | `redis` or `memory` (memory only for one server) |
| `REDIS_URL` | when STORE=redis | | Redis connection |
| `SIGNING_KEY` | yes | | 64 hex characters (32 bytes) used to sign tokens |
| `TRUST_PROXY` | no | `false` | Read the visitor IP from the proxy header (`client_ip.rs.md`) |
| `CHALLENGE_TTL_SECONDS` | no | 120 | Time to answer a challenge |
| `MIN_SOLVE_MS` | no | 1500 | Answers faster than this are refused |
| `TOKEN_TTL_SECONDS` | no | 300 | Time a website has to verify a token |
| `CHALLENGES_PER_MINUTE_PER_IP` | no | 20 | Rate limit |
| `FAILURES_BEFORE_BLOCK` | no | 10 | Wrong answers in 10 minutes before an IP is blocked |
| `BLOCK_MINUTES` | no | 10 | How long the block lasts |
| `SMTP_URL` | yes for the hosted platform | | Mail server for account emails |
| `MAIL_FROM` | with SMTP_URL | | Sender address of account emails |
| `SIGNUP_OPEN` | no | `true` | Set `false` on a private self-hosted copy |
| `RUST_LOG` | no | `info` | Log level |

Rules:

- `SIGNING_KEY` must be exactly 32 bytes after hex decoding. Refuse to start otherwise.
  Changing it makes every unverified token invalid, which is acceptable.
- Numbers must be positive. Refuse to start on a bad value instead of guessing.
