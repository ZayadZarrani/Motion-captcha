# Deploy

Files that describe how to run the platform in containers. Each one explains in
words what the real file must contain.

| File | Purpose |
|---|---|
| [Dockerfile.md](Dockerfile.md) | Builds one small image with the platform binary |
| [docker-compose.yml.md](docker-compose.yml.md) | Runs the platform, PostgreSQL, Redis and the reverse proxy together |
| [nginx.conf.md](nginx.conf.md) | HTTPS, headers and the forwarding of the visitor IP |

Order to start: database and Redis first, then the platform (it runs migrations on
start), then the proxy.
