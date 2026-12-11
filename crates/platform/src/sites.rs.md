# crates/platform/src/sites.rs

A site is one website protected by the CAPTCHA.

| Field | Meaning |
|---|---|
| id | Internal number |
| account | Owner |
| name | Free text, for the owner |
| domains | Allowed domains, 1 to 20 (for example `shop.ma`, which also allows `www.shop.ma`) |
| site key | Public key (see `keys.rs.md`) |
| secret hash | SHA-256 of the secret key |
| testing mode | Allows `localhost` and shows a "testing" label in the widget |
| enabled | When off, challenges are refused with `invalid-sitekey` |
| language | Default widget language: `ar`, `fr` or `en` |
| created, updated | Times |

Rules:

- Domains are stored in lower case, without scheme, port or path. Reject IP
  addresses unless testing mode is on.
- Removing a site deletes it at once and stops its keys; usage history is kept 30 days
  for the owner and then deleted.
