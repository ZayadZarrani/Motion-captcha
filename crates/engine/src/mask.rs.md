# crates/engine/src/mask.rs

Turns the answer text into a mask: one value per pixel, 1 inside a letter, 0 outside.

## Steps

1. Cell size `S` = scale (default 9). A letter is `5·S` wide and `7·S` tall.
   Gap between letters = `S × 1.1`, rounded to the nearest whole pixel.
2. Total width = number of letters × letter width + (number of letters − 1) × gap.
3. Start x = whole part of (frame width − total width) / 2.
4. Base y = whole part of (frame height − letter height) / 2.
5. For each character, left to right:
   - Draw one uniform number `r`. Letter y = base y + round((2r − 1) × jitter).
   - For every `#` cell at column `gx`, row `gy`, fill the square of `S × S` pixels
     starting at (x + gx·S, y + gy·S). Pixels outside the frame are skipped.
   - Move x right by letter width + gap.

With defaults: 4 letters × 45 px + 3 gaps × 10 px = 210 px, starting at x = 25.
