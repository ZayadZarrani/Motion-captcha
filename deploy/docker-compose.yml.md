# docker-compose.yml

Four services on one private network.

| Service | Image | Notes |
|---|---|---|
| app | built from Dockerfile | Environment from a `.env` file kept out of the repository; depends on db and redis being healthy |
| db | PostgreSQL 16 | Data in a named volume; password from `.env` |
| redis | Redis 7 | No volume needed; `maxmemory` 256 MB with eviction of keys that have an expiry |
| proxy | nginx | Ports 80 and 443 open to the world; certificates in a volume |

Only the proxy is reachable from outside. The app, database and Redis have no public
ports.

The `.env` file holds: `DATABASE_URL`, `REDIS_URL`, `STORE=redis`, `SIGNING_KEY`,
`PUBLIC_URL`, `TRUST_PROXY=true`, `SMTP_URL`, `MAIL_FROM`, `SIGNUP_OPEN`, and the
database password. A template of it, with empty values and a comment per line, is
shipped as `.env.example` in the built project.
