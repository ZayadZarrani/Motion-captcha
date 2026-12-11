# crates/api/src/routes/siteverify.rs

Handles `POST /v1/siteverify`, called by the website's own server, never by a browser.
Accepts form-encoded or JSON bodies with `secret`, `response` (the token) and, if
the website wants, `remoteip`.

## Steps

1. Missing secret → `missing-input-secret`. Missing token → `missing-input-response`.
2. Check the token signature and read it (`token.rs.md`). Bad or forged →
   `invalid-input-response`.
3. Load the site named in the token. Hash the given secret with SHA-256 and compare in
   constant time with the stored hash for that site. No match → `invalid-input-secret`.
   This also stops one site from verifying another site's tokens.
4. Token expired → `timeout-or-duplicate`.
5. Mark the nonce as used in the store with "set only if not already set", expiring
   with the token. If it was already set → `timeout-or-duplicate`.
6. Increase the site's "verified" counter.
7. Return `success: true`, the hostname the challenge was solved on and the solve time.

Always answer status 200 with `success` true or false and a list `error-codes`, so the
website's code has one shape to read. Never say which part of a secret was wrong.
