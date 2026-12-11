# crates/api/src/ratelimit.rs

## Limits

| Limit | Default | Response |
|---|---|---|
| Challenges per IP per minute | 20 | 429 `rate-limited` |
| Wrong answers per IP in 10 minutes | 10 → block | 429 `too-many-failures` for `BLOCK_MINUTES` |
| Challenges per site per minute | set by the site's plan | 429 `site-quota-exceeded` |

## How

- Fixed one-minute windows counted in the store. Simple and good enough here.
- IPv6 addresses are limited per /64 block, because one user usually holds the whole
  block.
- Responses for 429 include `Retry-After` in seconds.
