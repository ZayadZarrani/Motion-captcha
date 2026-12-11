# Contributing

## What we accept

- Changes to the descriptions: clearer wording, missing cases, wrong numbers.
- New test cases in `tests/`.
- New attack results in `tests/attack.md`, with how you got them.
- Translations of the widget texts in `widget/i18n.md`.

## What we do not accept

- Code files of any language. This repository is descriptions only; keep built code
  in your own copy.
- Changes that weaken a security rule without a test that shows why it is safe.

## Rights in your contribution

Before your first change is accepted, you agree in writing that:

- you wrote it, or have the right to give it;
- it is shared under this repository's license (CC BY-NC-SA 4.0);
- the project owner may also use it, change it and license it commercially, including
  in the owner's SaaS, without paying you.

Without this agreement the owner could not sell a platform that contains your work.

## How

1. Open an issue first for anything bigger than a typo.
2. Make the change in a branch, one subject per pull request.
3. Say which real file your change affects and why.
4. If a number in the API changes, say which sites it would break and how they move
   to the new behavior.

## Style

Short sentences. Tables for lists of fields, limits and errors. Every number with its
unit. No marketing words.

## Security problems

Never in a public issue. See docs/SECURITY.md.
