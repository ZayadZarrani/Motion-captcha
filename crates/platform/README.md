# crates/platform

The part that makes this a platform: people sign up, add their websites, get API
keys, and see how much their CAPTCHA is used. It is a library mounted by the API
binary under `/dashboard` (pages) and `/v1/account` (JSON for the pages).

| File | Job |
|---|---|
| `src/lib.rs.md` | Routes this crate adds |
| `src/accounts.rs.md` | Sign-up, login, sessions |
| `src/sites.rs.md` | Websites, allowed domains, settings |
| `src/keys.rs.md` | Site keys and secret keys |
| `src/usage.rs.md` | Counters and charts |
| `src/plans.rs.md` | Free and paid limits |
| `src/dashboard.rs.md` | The pages a site owner sees |
