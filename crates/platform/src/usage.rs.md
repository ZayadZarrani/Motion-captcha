# crates/platform/src/usage.rs

- Four counters per site per day (UTC): served, solved, failed, verified.
- The API increases them in the fast store; a background job adds them into the
  `usage_daily` table every minute.
- The dashboard shows the last 30 days as a simple bar chart and the solve rate
  (solved ÷ served).
- Warning shown to the owner: when solved is far above verified, the website is
  probably not checking tokens on its server, which means bots can skip the CAPTCHA.
