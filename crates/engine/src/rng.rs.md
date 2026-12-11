# crates/engine/src/rng.rs

Random source rules. This file is short but it is the most important for security.

## Production

- Every challenge uses a fresh ChaCha20 generator seeded with 32 bytes taken from the
  operating system's secure random source.
- Never use a small seed (for example a 32-bit number) or a fast non-cryptographic
  generator. The algorithm is public, so an attacker who sees the first frame could
  try every small seed until the frame matches and then read the answer directly.

## Converting random numbers

- "Uniform number" means: take the next 32-bit unsigned integer `u` and divide it by
  2^32, giving a value from 0 (included) to 1 (excluded).
- "Pick one of n" means: take the next 32-bit unsigned integer `u` and compute the
  whole part of `u × n / 2^32`, using 64-bit math so nothing overflows. This gives
  0 to n−1.
- "Integer between a and b" (both included) means `a` plus "pick one of (b − a + 1)".

## Tests

The test suite feeds the engine a scripted source that returns a fixed list of 32-bit
numbers, so results can be compared across implementations
(see [../../../tests/engine_vectors.md](../../../tests/engine_vectors.md)).
