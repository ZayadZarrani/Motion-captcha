# Dockerfile

Two stages.

## Stage 1: build

- Start from the official Rust image, a stable version not older than 1.83.
- Copy the workspace manifest and the three crates.
- Build in release mode for the whole workspace. The output is one binary,
  `motion-captcha`.

## Stage 2: run

- Start from a small Debian "slim" image (or distroless).
- Install only the CA certificates (needed for outgoing mail over TLS).
- Copy the binary and the `widget/` and dashboard template files the binary serves.
- Create a user without root rights and run as that user.
- Expose port 8080.
- The start command is the binary with no arguments; all settings come from
  environment variables.
- Health check: call `/health` every 30 seconds.

Final image target: under 50 MB.
