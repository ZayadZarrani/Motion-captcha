# Tests

Every build of the platform, in any form, must pass all of these before it is used
on a real site. Each file describes the test in words: what to set up, what to do,
what must come out.

| File | What it checks |
|---|---|
| [engine_vectors.md](engine_vectors.md) | The engine turns fixed random numbers into the exact expected text and image rules |
| [api_flow.md](api_flow.md) | The full challenge → answer → token → verify flow, and every refusal |
| [attack.md](attack.md) | The known frame-shift attack, run against each release, with the result recorded |
| [load.md](load.md) | Speed and memory under load |

Where the tests live in the built project: unit tests next to each part in
`crates/*/src`, and flow tests in `crates/api/tests/`. They run with the normal
Rust test command and must all pass in continuous integration.
