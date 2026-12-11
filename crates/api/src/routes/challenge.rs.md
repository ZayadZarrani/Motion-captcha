# crates/api/src/routes/challenge.rs

Handles `GET /v1/challenge?sitekey=...`.

## Steps

1. Read `sitekey`. Look it up (cached for 60 s). Unknown or disabled site →
   400 `invalid-sitekey`.
2. Check the request origin against the site's allowed domains (`origin.rs.md`).
   Not allowed → 403 `origin-not-allowed`.
3. Find the visitor IP (`client_ip.rs.md`). If the IP is blocked → 429
   `too-many-failures`. If it passed the per-minute limit → 429 `rate-limited`
   (`ratelimit.rs.md`).
4. Create a fresh secure random source and call the engine with the default settings
   (or the site's settings when that feature exists).
5. Pack the frames with `sprite`.
6. Create a challenge id: 16 random bytes, base64url.
7. Save in the store, with an expiry of `CHALLENGE_TTL_SECONDS`: id → answer text,
   site id, hostname, issue time (milliseconds).
8. Increase the site's "served" counter.
9. Return 200 with: id, width, height, frames, fps, sprite (PNG as a
   `data:image/png;base64,` address), expires_in. Header `Cache-Control: no-store`.

## Must never

- Return the answer, the mask, the settings or the random seed.
- Reuse a challenge id.
