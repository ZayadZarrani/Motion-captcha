# crates/engine

Library that builds one challenge. It has no network, database or clock access: it
takes a random source and a settings value and returns the answer text plus the
frames. The API server is its only caller.

## Output of one call

| Field | Meaning |
|---|---|
| text | The answer, 4 characters from the allowed alphabet |
| width, height | Frame size in pixels (default 260 × 100) |
| frames | List of black-and-white images, one per frame (default 40) |
| fps | Playback speed (default 25) |
| mask | The letter shape used to build the frames. Used by tests only; never sent out |

## Default settings

| Setting | Default | Meaning |
|---|---|---|
| width × height | 260 × 100 | Frame size |
| frames | 40 | Number of frames in one loop (1.6 s at 25 fps) |
| fps | 25 | Playback speed |
| length | 4 | Number of characters |
| scale | 9 | Pixels per font cell, so a letter is 45 × 63 px |
| dot radius | 2 | Dot size in pixels |
| density | 0.012 | Dots per pixel, in each of the two fields |
| speed | 1.6 to 2.4 | Pixels per frame, picked at random per field |
| min angle gap | 0.6 × π | Smallest angle between letter motion and background motion |
| lifetime | 4 to 9 | Frames a dot lives before it jumps to a new random place |
| coherence | 0.85 | Share of letter dots that follow the letter motion; the rest wander |
| jitter | 6 | Largest random vertical shift of each letter, in pixels |

All settings can be overridden per site later (see `ROADMAP.md`), but every
implementation must produce these defaults.

## Files

| File | Job |
|---|---|
| `src/lib.rs.md` | Public entry point and the order of steps |
| `src/rng.rs.md` | Random source rules |
| `src/font.rs.md` | Alphabet and 5 × 7 letter shapes |
| `src/mask.rs.md` | Turns the text into a letter mask |
| `src/field.rs.md` | The two moving dot fields |
| `src/render.rs.md` | Draws dots into frames through the mask |
| `src/sprite.rs.md` | Packs all frames into one PNG image |
