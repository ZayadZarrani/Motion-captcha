# vendor/hmac and sha2

- HMAC-SHA256 signs and checks tokens (`crates/api/src/token.rs.md`).
- SHA-256 hashes secret keys, session tokens and email links before they are stored.
  These values are long and random, so a plain fast hash is enough for them; user
  passwords use Argon2 instead.
