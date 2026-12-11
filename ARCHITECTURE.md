# Architecture

## Parts

| Part | Folder | Job |
|---|---|---|
| Engine | `crates/engine` | Builds one challenge: picks letters, moves two dot fields, renders frames, packs them into one image. Pure library, no network, no database. |
| API server | `crates/api` | Public HTTP service. Hands out challenges, checks answers, issues one-time tokens, verifies tokens for websites. Enforces rate limits. |
| Platform | `crates/platform` | Accounts, sites, site keys and secret keys, usage counters, dashboard pages. |
| Widget | `widget/` | Small script a website loads. Shows the moving challenge and an input, talks to the API, puts the token in the form. |
| SDK notes | `sdk/` | How a website's backend calls the verify endpoint from common languages. |
| Database | `db/` | PostgreSQL for accounts, sites, keys and daily usage. |
| Fast store | Redis | Live challenges, used tokens, rate-limit counters. Everything here expires on its own. |

The API server and the platform run as one Rust binary with two groups of routes, so a
self-hoster runs one program plus PostgreSQL and Redis. A single small site can run
with the in-memory store instead of Redis (see `crates/api/src/store.rs.md`).

## One verification, end to end

1. The visitor's browser loads the widget with the site key.
2. Widget asks the API for a challenge. The API checks the site key and the origin,
   applies rate limits, asks the engine for a new challenge, keeps the answer in the
   fast store for 2 minutes, and returns only the image and timing data.
3. The visitor types the letters. Widget sends the challenge id and the answer.
4. The API deletes the challenge (one try only), checks time limits and the answer,
   and on success returns a signed token valid 5 minutes.
5. The website's form posts the token to the website's own server.
6. The website's server calls verify with the token and its secret key. The API checks
   signature, expiry, site match and that the token was never used before, then
   marks it used and answers success.
7. Usage counters are increased for the site (challenges served, solved, failed,
   verified).

## Rules that hold everywhere

- The answer letters never leave the server before the visitor answers.
- Every challenge gets fresh randomness from the operating system's secure random
  source. The project's files are public, so anything predictable can be replayed by an
  attacker (see `docs/SECURITY.md`).
- Secret keys are stored only as hashes. A secret key is shown once, at creation.
- All times are UTC. All public responses are JSON with UTF-8.
