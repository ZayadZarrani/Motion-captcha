# crates/api/src/token.rs

The one-time token handed to the browser after a correct answer.

## Content

| Field | Meaning |
|---|---|
| s | Site id |
| h | Hostname the challenge was solved on |
| n | Nonce: 12 random bytes, base64url |
| i | Issue time, milliseconds since 1970, UTC |
| e | Expiry time, same unit |

## Format

`<payload>.<signature>`, where payload is the fields above as compact JSON encoded
in base64url without padding, and signature is HMAC-SHA256 of the payload text with
`SIGNING_KEY`, also base64url without padding.

## Reading a token

1. Refuse anything longer than 600 characters or without exactly one dot.
2. Recompute the signature and compare in constant time.
3. Only then decode the payload. Refuse when a field is missing or of the wrong type.

Tokens carry no answer and no visitor data. Single use is enforced by the store
(`store.rs.md`), not by the token itself.
