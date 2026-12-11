# vendor/tracing and tracing-subscriber

Structured logs as JSON lines, with the request id on every line. Log level from the
`RUST_LOG` environment variable. Fields that must never be logged: answers, tokens,
secret keys, passwords, session cookies, full IP addresses.
