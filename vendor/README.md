# vendor

Third-party Rust libraries (crates) the platform uses, and why. Each has its own short
file. Rules for all of them:

- Use the latest stable release at build time and commit `Cargo.lock`, so every build
  of a given version uses exactly the same code.
- Run a dependency audit (known-vulnerability check) in CI and before each release.
- Add a library only when it saves real work or real risk; write the reason in a new
  file here in the same pull request.

| Library | Used by | Purpose | File |
|---|---|---|---|
| tokio | api | Async runtime | `tokio.md` |
| axum | api, platform | HTTP routes | `axum.md` |
| tower-http | api | CORS, size limit, timeout, request id | `tower-http.md` |
| serde, serde_json | all | JSON in and out | `serde.md` |
| rand, rand_chacha | engine, api, platform | Secure randomness | `rand_chacha.md` |
| png | engine | Encode the sprite | `png.md` |
| hmac, sha2 | api, platform | Token signature, key hashing | `hmac-sha2.md` |
| subtle | api, platform | Constant-time comparison | `subtle.md` |
| base64 | api, platform | base64url for ids, tokens, images | `base64.md` |
| redis | api | Fast store | `redis.md` |
| sqlx | api, platform | PostgreSQL and migrations | `sqlx.md` |
| argon2 | platform | Password hashing | `argon2.md` |
| tracing | all | Structured logs | `tracing.md` |
| askama | platform | Dashboard HTML templates | `askama.md` |
| dashmap | api | In-memory store | `dashmap.md` |
| lettre | platform | Sending emails | `lettre.md` |
