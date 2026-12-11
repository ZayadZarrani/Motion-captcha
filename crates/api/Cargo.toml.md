# crates/api/Cargo.toml

- Package `motion-captcha-api`, builds the binary `motion-captcha`.
- Depends on the two local crates `engine` and `platform`.
- Uses the async runtime, the HTTP framework, JSON, HMAC and SHA-256, base64, the
  Redis client, the PostgreSQL client, logging and the CORS layer. Each library and
  the reason for it is in [../../vendor/README.md](../../vendor/README.md).
