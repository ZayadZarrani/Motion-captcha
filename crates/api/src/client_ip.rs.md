# crates/api/src/client_ip.rs

Finds the visitor's IP for rate limits.

- When `TRUST_PROXY` is off, use the address of the connection.
- When on, use the first address in the `X-Forwarded-For` header, which the reverse
  proxy in `deploy/` sets. Turn this on only behind that proxy, otherwise visitors can
  fake their IP.
- The IP is used for limits only. It is not stored in PostgreSQL and not written to
  logs in full (logs keep the first three parts of an IPv4 address or the /48 of an
  IPv6 address).
