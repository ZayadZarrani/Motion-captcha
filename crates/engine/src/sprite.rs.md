# crates/engine/src/sprite.rs

Packs all frames into one image so the browser downloads a single file.

## Format

- Frames are stacked top to bottom: frame 0 at the top. The image is
  `width` × (`height` × number of frames).
- PNG, 1 bit per pixel, grayscale. Black (0) = dot, white (1) = empty.
  No colour, no transparency, no extra chunks (no text, no time, no metadata).
- Compression level 9.
- With defaults the file is about 55 KB.

## Why one image

- One request instead of 40.
- The browser draws one slice per frame, which is light on phones.

An attacker gets every frame at once this way. That is accepted: a screen recording
gives the same frames anyway (see `docs/SECURITY.md`).
