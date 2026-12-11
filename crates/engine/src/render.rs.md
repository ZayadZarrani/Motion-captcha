# crates/engine/src/render.rs

Draws one frame from the two fields and the mask.

## Steps for one frame

1. Start with a white frame (all pixels 0).
2. For each dot of the letter field: round its position to the nearest pixel. If the
   mask at that pixel (wrapping around the edges) is 1, draw a filled disk there.
3. For each dot of the background field: same, but draw only if the mask is 0.
4. A disk of radius `r` is every pixel offset (dx, dy) with
   dx² + dy² ≤ r² + 0.6 r. Pixels outside the frame are skipped.
5. Dots are whole disks even when they sit at a letter edge. Never cut a dot along
   the mask line: cut dots would draw the letter outline in a single frame.

The result is one value per pixel: 1 = black dot, 0 = white.
