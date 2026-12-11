# Security

## What we protect against

| Attacker | Example | Status |
|---|---|---|
| Simple scripts | Form spam bots that post directly | Stopped: no valid token without the server flow |
| General AI agents | Browser agents and computer-use agents reading screenshots | Stopped today (MVCAP study: near chance) |
| Multimodal models given a frame | Upload a screenshot to a chat model | Stopped: one frame is noise |
| Dedicated solver | A programmer writes code for this CAPTCHA | **Not stopped**, only slowed (see below) |
| Human solving farms | People paid to solve challenges | Not stopped, like every CAPTCHA |
| Token replay | Reuse a solved token | Stopped: one use, 5 minutes, bound to the site |
| Key theft by another site | Use your site key on their page | Stopped by the allowed-domain check |

## The known attack, tested

While writing this spec a reference prototype was built and attacked. The attack
needs no AI:

1. Take two frames in a row.
2. For each small shift (up to 3 pixels in every direction), count, around each
   pixel, how many dots in the first frame have a dot at that shift in the second.
3. The most common best shift across the image is the background motion. The next
   one, not next to it, is the letter motion.
4. Mark the pixels where the letter shift wins. The letters appear.
5. Any OCR or chat model reads them.

Results with the reference prototype:

| Settings | Result |
|---|---|
| Defaults (40 frames, lifetime 4–9, coherence 0.85) | All 4 letters clearly readable |
| 12 frames, lifetime 2–4, coherence 0.6 | 3 of 4 letters readable, 1 unclear |

The same lesson was published for NuCaptcha in 2012 (77% broken with optical flow)
and for emerging-image CAPTCHAs in 2015 (contours visible by overlaying 3 frames).
Sources in [../PROBLEM.md](../PROBLEM.md).

**Conclusion:** anything a human eye can extract from the pixels, a program written
for it can extract too. Tightening the dot settings hurts humans before it stops this
attack. The motion challenge is a strong filter against general AI and a cost for
dedicated attackers, not a wall.

## Layers that carry the rest

| Layer | Where |
|---|---|
| One try per challenge, 2-minute life | `crates/api/src/routes/answer.rs.md` |
| Answers under 1.5 s refused | same |
| Rate limits and blocks per IP | `crates/api/src/ratelimit.rs.md` |
| Tokens signed, one use, 5 minutes, bound to site and domain | `crates/api/src/token.rs.md` |
| Secure random per challenge (no seed guessing) | `crates/engine/src/rng.rs.md` |
| Allowed domains per site key | `crates/api/src/origin.rs.md` |

Planned (see ROADMAP.md): proof of work in the browser, rotating challenge types,
per-site difficulty, signals from how the visitor types.

## Why the random source matters so much here

The generator is public. If a challenge came from a small seed, an attacker could
render every seed until the first frame matched and read the answer without any
image work. Therefore each challenge uses a fresh 256-bit seed from the operating
system and a cryptographic generator. Tests check that two challenges never share
a seed path (see `tests/engine_vectors.md`).

## Prior art

US patent 8893034 (Yahoo, filed 2010) covers text visible only through the
different motion of dot patterns. Google Patents lists it as expired for unpaid fees.
That is not a legal opinion; anyone running a commercial service should ask a lawyer.

## Reporting a problem

Report security problems privately to the project owner's security address (to be
added) and not in public issues. Give steps to reproduce. We answer within 7 days.
