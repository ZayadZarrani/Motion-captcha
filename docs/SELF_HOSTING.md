# Self-hosting

Run your own copy instead of using the hosted platform.

## Needs

- A Linux server with 1 CPU and 1 GB of memory is enough for a few thousand
  challenges per hour.
- PostgreSQL 16 or newer.
- Redis 7 or newer, or `STORE=memory` for a single server.
- A domain with HTTPS (the reverse proxy in `deploy/` gets certificates).

## Steps

1. Build the platform from these files (see [../AGENTS.md](../AGENTS.md)), or use a
   build you trust.
2. Create the database and a user for it.
3. Generate a signing key: 32 random bytes written as 64 hex characters.
4. Set the environment variables from `crates/api/src/config.rs.md`. For a private
   copy set `SIGNUP_OPEN=false` and create your one account from the command line.
5. Start with the container files described in [../deploy/README.md](../deploy/README.md).
6. Open `/dashboard`, add your site, and follow [INTEGRATION.md](INTEGRATION.md).

## Backups

Back up PostgreSQL daily. Redis holds nothing that needs a backup. Keep the signing
key in a password manager: if it is lost, generate a new one; only tokens in flight
(at most 5 minutes old) stop working.

## Updates

Read the changelog, back up the database, replace the binary or container, restart.
Migrations run on start.
