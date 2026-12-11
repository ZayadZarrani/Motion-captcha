# crates/api/src/origin.rs

Stops other websites from using someone's site key.

- Each site has a list of allowed domains, set in the dashboard.
- On `GET /v1/challenge`, read the `Origin` header (or `Referer` if no Origin).
  Its host must equal an allowed domain or be a subdomain of one.
- `localhost` is allowed only when the site has "testing mode" on.
- The matched host is saved with the challenge and goes into the token, so the
  website can check on verify that the token came from its own domain.
- CORS answers echo the allowed origin only, never `*`.
