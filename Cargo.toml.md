# Cargo.toml (workspace root)

Describes the Rust workspace. The real file must:

- Declare a workspace with three members: `crates/engine`, `crates/api`,
  `crates/platform`.
- Set edition 2021 or newer and one shared version number for all crates, starting
  at 0.1.0.
- Hold shared dependency versions in the workspace dependency table so every crate
  uses the same versions. The list of libraries and the reason for each is in
  [vendor/README.md](vendor/README.md).
- Set the release profile to optimise for speed, with link-time optimisation on and
  debug symbols stripped, because challenge rendering is the hot path.
- The binary that runs in production is built from `crates/api`; it links
  `engine` and `platform` as libraries.
