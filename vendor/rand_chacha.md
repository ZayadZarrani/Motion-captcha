# vendor/rand and rand_chacha

- `rand_chacha` gives the ChaCha20 generator that the engine uses for one challenge.
- It is seeded with 32 bytes from the operating system's secure source (through
  `rand`'s OS generator).
- Also used for challenge ids, nonces, session tokens and keys.
- Never use `rand`'s small or non-cryptographic generators anywhere in this project.
  See `crates/engine/src/rng.rs.md` for why.
