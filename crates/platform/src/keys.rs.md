# crates/platform/src/keys.rs

## Site key (public)

- Format: `mc_site_` followed by 24 random base62 characters.
- Shown in the dashboard any time. Goes into the website's HTML.

## Secret key (private)

- Format: `mc_secret_` followed by 43 random base62 characters (about 256 bits).
- Shown **once**, when the site is created or the secret is rotated. Only its SHA-256
  hash is stored. If the owner loses it, they rotate.
- Rotation makes the old secret stop at once. A grace period is a later feature.

## Why the prefixes

They make leaked keys easy to recognise, so secret scanners (for example on GitHub)
can be told to look for `mc_secret_`.
