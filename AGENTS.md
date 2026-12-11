# For anyone (person or AI) building from these files

This repository has no code on purpose. Each `.md` file describes the real file of
the same name without `.md`. To get a working platform, you build those files in Rust
from the descriptions.

## Order to read

1. README.md, PROBLEM.md, ARCHITECTURE.md
2. docs/API.md and docs/SECURITY.md
3. crates/engine (start with README.md, then each file in src)
4. crates/api, then crates/platform
5. db, widget, sdk, deploy
6. tests

## Rules

- Language: Rust for the platform (stable, edition 2021). The widget is the only part
  in JavaScript, because it runs in visitors' browsers.
- Use only the libraries listed in `vendor/`. Ask the project owner before adding one.
- Follow the numbers in the files exactly: sizes, times, limits, key formats, error
  names. They are part of the API that sites depend on.
- Every test in `tests/` must pass.
- Keep your built code in your own copy. Do not send code back to this repository;
  send changes to the descriptions instead (see CONTRIBUTING.md).
- Your copy falls under LICENSE.md: non-commercial use only unless the owner gave you
  a commercial license. Give it a different name than "Motion CAPTCHA".
- Never weaken the random source, the one-use rules or the server-side check, even
  for a demo.

## When a description is unclear

Do not guess. Open an issue that quotes the unclear sentence, and propose a clearer
one.
