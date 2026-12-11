# crates/engine/Cargo.toml

- Package name `motion-captcha-engine`, library only.
- Dependencies: the random-number traits and the ChaCha generator, and a PNG encoder
  (see [../../vendor/README.md](../../vendor/README.md)). Nothing else: the engine
  must stay small and easy to audit.
