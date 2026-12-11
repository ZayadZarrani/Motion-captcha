# crates/platform/src/plans.rs

Limits per account. The numbers below are starting values for the hosted platform;
a self-hosted copy can set them all to unlimited.

| Plan | Sites | Challenges per month | Per-site rate |
|---|---|---|---|
| Free | 3 | 10,000 | 60 per minute |
| Paid | to be decided by the owner | | |

- When a site passes its monthly number, challenges answer 429
  `site-quota-exceeded` and the owner gets an email at 80% and 100%.
- Prices and payment are not part of v0.1 (see `ROADMAP.md`).
