# crates/engine/src/field.rs

A dot field is a set of dots that all share one motion. There are two fields:

- the **letter field**, only visible inside the mask;
- the **background field**, only visible outside the mask.

Both fields cover the whole frame with the same density, so a single frame has no
difference in density between letters and background. This is what makes a still
frame look like plain noise.

## Picking the motion

In this order:

1. Letter speed = uniform between speed min and speed max.
2. Background speed = same rule.
3. Letter angle `aT` = uniform × 2π.
4. Background angle `aB` = `aT` + min gap + uniform × (2π − 2 × min gap).

So the two directions always differ by at least the min gap (108° with defaults)
and the direction changes with every challenge. Velocity = speed × (cos angle,
sin angle), in pixels per frame, y pointing down.

## Creating a field

Number of dots = round(width × height × density) (312 with defaults). For each dot,
in this order:

1. x = uniform × width, y = uniform × height.
2. lifetime = integer between lifetime min and lifetime max.
3. age = pick one of lifetime (so dots do not all die on the same frame).
4. coherent = uniform < coherence. The background field uses coherence 1, so all its
   dots are coherent, but the number is still drawn to keep the order identical.

## Moving a field by one frame

For each dot:

1. Age increases by 1.
2. If age reached lifetime: draw new x and y (uniform), set age to 0, and skip the
   move for this frame.
3. Otherwise, if coherent: add the field velocity.
   If not coherent: draw an angle (uniform × 2π) and move by the average speed in
   that direction.
4. Wrap x and y around the frame edges, so dots leaving one side come back on the
   other.

## Why each part exists

| Part | Purpose |
|---|---|
| Two fields with equal density | A single frame is noise |
| Random direction per challenge | No fixed direction a solver can rely on |
| Limited lifetime | Dots do not travel far, so long tracks are not available |
| Partial coherence | Letter motion is less clean for frame-matching code |

The last two raise the cost of the known attack but do not stop it
(see [../../../docs/SECURITY.md](../../../docs/SECURITY.md)).
