# crates/engine/src/lib.rs

Public entry point of the engine.

## What it exposes

- A settings type holding every value in the defaults table of the crate README, with
  a function that returns the defaults.
- A challenge type holding text, width, height, frames, fps and mask.
- One function, `generate`, that takes a random source and settings and returns a
  challenge.

## Order of steps inside `generate`

The order matters: two implementations given the same random source must draw the
same numbers in the same order.

1. **Text.** Draw `length` numbers from the random source. Each picks one character
   (rule in `rng.rs.md` and `font.rs.md`).
2. **Mask.** Build the letter mask. For each character, left to right, draw one number
   for its vertical jitter (`mask.rs.md`).
3. **Motion.** Draw, in this order: letter speed, background speed, letter angle,
   background angle (`field.rs.md`).
4. **Fields.** Create the letter field, then the background field. For each dot,
   in this order: x, y, lifetime, starting age, and (letter field only for coherence,
   but drawn in both) whether it is coherent.
5. **Frames.** For each frame: draw the letter field through the mask, draw the
   background field outside the mask, store the frame, then move the letter field,
   then move the background field.

## Errors

`generate` never fails with valid settings. Settings are validated once when the
server starts: width and height between 100 and 1000, frames between 8 and 120,
length between 3 and 8, and the letters must fit inside the width.
