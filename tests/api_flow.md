# API flow tests

Run against a fresh platform with one test site (domain `localhost`, testing mode
on) and the memory store.

| # | Do | Expect |
|---|---|---|
| 1 | Get a challenge with the right site key and origin | 200, all fields present, sprite under 80 KB |
| 2 | Get a challenge with an unknown site key | 400 invalid-sitekey |
| 3 | Get a challenge from a page on another domain | 403 origin-not-allowed |
| 4 | Answer right away (under 1.5 s) | success false, too-fast |
| 5 | Answer the same challenge again | unknown-or-used-challenge |
| 6 | New challenge, wait 1.5 s, wrong answer | success false, wrong-answer |
| 7 | New challenge, wait 1.5 s, right answer in lower case with spaces | success true, a token |
| 8 | Verify that token with the wrong secret | success false, invalid-input-secret |
| 9 | Verify that token with the right secret | success true, hostname localhost |
| 10 | Verify the same token again | success false, timeout-or-duplicate |
| 11 | Change one character of a token and verify | success false, invalid-input-response |
| 12 | Verify a token after 5 minutes (move the test clock) | success false, timeout-or-duplicate |
| 13 | Answer a challenge after 2 minutes | challenge-expired |
| 14 | Ask for 21 challenges in one minute from one IP | the 21st gets 429 rate-limited |
| 15 | Make 10 wrong answers in 10 minutes | next request gets 429 too-many-failures |
| 16 | Two IPv6 addresses in the same /64 | share one limit |
| 17 | Site over its monthly quota | 429 site-quota-exceeded |
| 18 | Restart the platform with the Redis store between steps 7 and 9 | token still verifies once |

In test mode the right answer is read from the store directly by the test, never from
any API response.
