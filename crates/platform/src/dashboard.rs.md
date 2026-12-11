# crates/platform/src/dashboard.rs

Server-rendered pages, no heavy front-end framework. Available in Arabic (right to
left), French and English.

| Page | Content |
|---|---|
| Sign-up / login | Email, password, Motion CAPTCHA |
| Sites list | Name, domains, solve rate today, button "Add site" |
| Add site | Name, domains, language → shows site key and secret key once, with copy buttons and a warning to save the secret |
| Site page | Keys (secret hidden), domains, testing mode, enabled switch, 30-day chart, "Rotate secret", "Delete site", and the two integration steps with the site key filled in |
| Account | Email, password change, delete account |

Every destructive button (rotate, delete) asks for confirmation by typing the site
name.
