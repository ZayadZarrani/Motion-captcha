# crates/api/src/routes/answer.rs

Handles `POST /v1/answer` with `challenge_id` and `answer`.

## Steps

1. Read and **delete** the challenge from the store in one atomic step. A challenge
   gets one try only, right or wrong.
2. Find the visitor IP. If blocked → 429 `too-many-failures`.
3. Refuse, counting a failure for the IP, when:
   - the challenge was not found → `unknown-or-used-challenge`;
   - it expired → `challenge-expired`;
   - less than `MIN_SOLVE_MS` passed since it was issued → `too-fast`;
   - the answer is wrong → `wrong-answer`.
   These come back as status 200 with `success: false`, so the widget can show the
   right message.
4. Compare the answer like this: remove all spaces, change to capital letters, then
   compare in constant time against the stored text.
5. When failures for the IP reach `FAILURES_BEFORE_BLOCK` in 10 minutes, block the IP
   for `BLOCK_MINUTES`.
6. On success: build a token (`token.rs.md`) with site id, a 12-byte random nonce,
   hostname, issue time and expiry = now + `TOKEN_TTL_SECONDS`. Increase the site's
   "solved" counter. Return `success: true` and the token.
7. On failure increase the site's "failed" counter.
