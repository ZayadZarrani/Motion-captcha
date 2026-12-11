# Attack test

This test does not pass or fail a build. It measures how much the design resists the
known attack, so that changes to the engine are judged honestly.

## The attack, in words

See [../docs/SECURITY.md](../docs/SECURITY.md), section "The known attack". It needs
only the sprite image and simple arithmetic: compare each frame with the next at small
shifts, find the background shift and the letter shift, and mark where the letter
shift wins.

## How to run it

1. Get 100 challenges in test mode, keeping the right answers aside.
2. Run the attack on each sprite and pass the resulting picture to an ordinary OCR tool.
3. Count how many answers come out fully right.

## Record

| Date | Engine settings | Fully right | Notes |
|---|---|---|---|
| 2026-12-11 | Reference prototype, defaults | Letters clearly readable by eye on the sample tried | Measured on single samples, not 100; first full run still to do |
| 2026-12-11 | 12 frames, lifetime 2–4, coherence 0.6 | 3 of 4 letters readable on the sample | Same |

Any engine change must add a row. A change that makes this number go up must not be
released. A change that makes it go down is only worth it if humans still pass (see
the accessibility study in ROADMAP.md).
