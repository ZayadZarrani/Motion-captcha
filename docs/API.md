# API reference (v1)

Base address: the platform's `PUBLIC_URL`, for example `https://captcha.example.com`.
All responses are JSON in UTF-8. Times are UTC.

## 1. Get a challenge (browser → API)

`GET /v1/challenge?sitekey=<site key>`

Called by the widget. Needs an allowed `Origin`.

Success, status 200:

| Field | Type | Meaning |
|---|---|---|
| id | text | Challenge id, one try only |
| width, height | number | Size of one frame in pixels |
| frames | number | Number of frames in the sprite |
| fps | number | Playback speed |
| sprite | text | PNG image as a `data:image/png;base64,` address; frames stacked top to bottom |
| expires_in | number | Seconds left to answer |

Errors:

| Status | error | When |
|---|---|---|
| 400 | invalid-sitekey | Unknown or disabled site |
| 403 | origin-not-allowed | Page domain not in the site's list |
| 429 | rate-limited | Too many challenges from this IP |
| 429 | too-many-failures | This IP is blocked for a while |
| 429 | site-quota-exceeded | The site used its monthly quota |

## 2. Send an answer (browser → API)

`POST /v1/answer`, JSON body:

| Field | Type | Meaning |
|---|---|---|
| challenge_id | text | From step 1 |
| answer | text | What the visitor typed; case and spaces ignored |

Always status 200 unless rate-limited:

| Field | Type | Meaning |
|---|---|---|
| success | true / false | |
| token | text | Only on success; valid 5 minutes, one use |
| error | text | Only on failure: `unknown-or-used-challenge`, `challenge-expired`, `too-fast`, `wrong-answer` |

## 3. Verify a token (website server → API)

`POST /v1/siteverify`, form-encoded or JSON:

| Field | Required | Meaning |
|---|---|---|
| secret | yes | The site's secret key |
| response | yes | The token from the form field `mc-token` |
| remoteip | no | Visitor IP, for logs and future checks |

Always status 200:

| Field | Type | Meaning |
|---|---|---|
| success | true / false | Accept the form only when true |
| hostname | text | Domain where the challenge was solved |
| challenge_ts | text | Time of solving, ISO 8601 |
| error-codes | list of text | Empty on success |

Error codes:

| Code | Meaning |
|---|---|
| missing-input-secret | No secret sent |
| invalid-input-secret | Wrong secret, or the token belongs to another site |
| missing-input-response | No token sent |
| invalid-input-response | Token damaged or forged |
| timeout-or-duplicate | Token expired or already used |

The names match Cloudflare Turnstile and reCAPTCHA where the meaning is the same, so
code written for them needs few changes.

## 4. Health

`GET /health` → 200 `ok`, or 503 when the database or store is down.

## 5. Account API (dashboard)

Used by the dashboard pages; needs a session cookie. Listed in
[../crates/platform/src/lib.rs.md](../crates/platform/src/lib.rs.md).

## Versioning

Everything above is v1. Fields may be added; fields are never removed or changed in
meaning inside v1. Breaking changes go to `/v2/`.
