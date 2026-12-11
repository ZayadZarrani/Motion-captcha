# Motion CAPTCHA

A bot-protection platform. A website takes an API key from the platform, places the
Motion CAPTCHA widget where it would place reCAPTCHA or Turnstile, and checks each
answer through the API. The challenge is text drawn with moving black dots: every
single frame is random noise, so a screenshot shows nothing, while a person reads the
word at once.

## This repository holds no code

Every file here is Markdown. The folder tree is the real tree of the project, and each
file is named after the source file it stands for, with `.md` added
(`crates/api/src/token.rs.md` describes `token.rs`). Each file explains in plain words
what the real file must contain and do. No PHP, no Rust, no JavaScript, no SQL is
written here.

Anyone can take these files, give them to an AI coding agent or a developer, and get
their own private, non-commercial copy of the platform. Start with
[AGENTS.md](AGENTS.md). Selling it or running it as a SaaS is reserved to the owner
(see [LICENSE.md](LICENSE.md)).

Arabic summary: [README.ar.md](README.ar.md)

## How a website uses it

1. Create an account on the platform dashboard and add a site. The dashboard gives a
   **site key** (public, goes in the web page) and a **secret key** (private, stays on
   the website's server).
2. Put the widget on the form (see [widget/README.md](widget/README.md)).
3. When the visitor solves the challenge, the widget adds a one-time token to the form.
4. The website's server sends the token and its secret key to the verify endpoint and
   accepts the form only if the answer is success.

Full guide: [docs/INTEGRATION.md](docs/INTEGRATION.md). API reference:
[docs/API.md](docs/API.md).

## The tree

```
motion-captcha/
├── README.md               this file
├── README.ar.md            Arabic summary
├── PROBLEM.md              the real problem, with sources
├── ARCHITECTURE.md         how the parts fit together
├── AGENTS.md               how an AI agent builds the platform from these files
├── ROADMAP.md              what comes next
├── CONTRIBUTING.md         how to propose changes
├── LICENSE.md              non-commercial license (CC BY-NC-SA 4.0)
├── COMMERCIAL.md           selling and SaaS: owner only
├── Cargo.toml.md           the Rust workspace
├── crates/
│   ├── engine/             draws the challenge (letters, dots, frames)
│   ├── api/                public API: challenge, answer, siteverify
│   └── platform/           accounts, sites, API keys, usage, dashboard
├── widget/                 the box shown in the visitor's browser
├── sdk/                    how a site's backend calls verify, per language
├── db/migrations/          database tables
├── vendor/                 third-party libraries and why each is used
├── docs/                   API, integration, security, self-hosting
├── tests/                  what every build must pass
└── deploy/                 container and reverse proxy
```

## Honest status

- Specification v0.1, December 2026.
- Strong today against general AI agents that read screenshots. A September 2026
  study of this same design measured humans at 100% and AI agents near chance
  ([PROBLEM.md](PROBLEM.md)).
- Not unbreakable: a programmer who writes a solver for this exact CAPTCHA can read
  the letters by comparing frames. The platform adds server-side layers for that
  reason ([docs/SECURITY.md](docs/SECURITY.md)).

## Author

Zayad Zaraani (زياد زرعاني), for REDPASS GROUP.

## License

Source available under CC BY-NC-SA 4.0: free for personal and non-commercial use;
selling it or running it as a SaaS needs a commercial license from the owner, REDPASS GROUP. See
[LICENSE.md](LICENSE.md) and [COMMERCIAL.md](COMMERCIAL.md).
