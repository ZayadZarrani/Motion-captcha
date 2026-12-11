# nginx.conf

## What it does

- Redirects port 80 to HTTPS, except the path certificate renewal needs.
- Serves HTTPS on 443 with TLS 1.2 and 1.3 only.
- Forwards every request to the app on port 8080.
- Sets the visitor IP header that the app reads when `TRUST_PROXY=true`, replacing
  any value the visitor sent (otherwise a bot could fake its IP and skip the rate
  limit).

## Headers it adds

| Header | Value |
|---|---|
| Strict-Transport-Security | one year, include subdomains |
| X-Content-Type-Options | nosniff |
| Referrer-Policy | strict-origin-when-cross-origin |

Frame and content-security rules are set by the app itself, because the widget must
load inside other sites' pages while the dashboard must not.

## Limits

- Request body at most 16 KB (no endpoint needs more).
- A second, coarse rate limit per IP in nginx as a first wall, looser than the app's.
- Timeouts of 10 seconds.
