# Engine test vectors

These pin down the engine so that every build draws the same text from the same
random numbers.

## Letter picking

Rule (from `crates/engine/src/rng.rs.md`): take a 32-bit random number u, multiply by
24 (the alphabet size) in 64-bit arithmetic, shift right by 32. The result is the
position in the alphabet `A C D E F H J K L M N P R T U V W X Y 3 4 6 7 9`
(positions 0 to 23).

| Four 32-bit numbers | Positions | Text |
|---|---|---|
| 2581720956, 1925393290, 3661312704, 0 | 14, 10, 20, 0 | UN4A |
| 0, 4294967295, 2147483648, 1073741824 | 0, 23, 12, 6 | A9RJ |
| 178956970, 178956971, 3000000000, 123456789 | 0, 1, 16, 0 | ACWA |

The third row checks the edge: 178956970 is the largest number that still gives
position 0, and 178956971 is the first that gives position 1.

## Seed rules

| Test | Must hold |
|---|---|
| 10,000 challenges in a row | No two share the same 32-byte seed |
| Same seed given twice in test mode | Exactly the same text and the same image bytes |
| Production mode | There is no way to pass a seed in from outside |

## Image rules

For a fixed seed in test mode:

| Check | Must hold |
|---|---|
| Image size | 260 wide, 100 × 40 = 4000 high |
| Colors | Only two: white background, black dots |
| Any single frame | Black pixel share between 8% and 16%, inside and outside the letters alike (the difference between the two must be under 2 points) |
| File size | Under 80 KB |
| Text | Never contains a letter outside the alphabet; always 4 letters |

The equal black share inside and outside the letters is the core property: if one
frame showed more dots inside the letters, a still screenshot would show the text.
