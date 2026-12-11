# crates/engine/src/font.rs

## Alphabet

24 characters, in this exact order (index 0 to 23):

`A C D E F H J K L M N P R T U V W X Y 3 4 6 7 9`

Left out on purpose because people confuse them: 0 O, 1 I, 2 Z, 5 S, 8 B, G, Q.
Answers are compared without case, so the visitor may type small letters.

## Letter shapes

Each character is a grid of 5 columns × 7 rows. `#` is ink, `.` is empty.
Rows are listed from top to bottom.

```
A  .###.  #...#  #...#  #####  #...#  #...#  #...#
C  .###.  #...#  #....  #....  #....  #...#  .###.
D  ####.  #...#  #...#  #...#  #...#  #...#  ####.
E  #####  #....  #....  ####.  #....  #....  #####
F  #####  #....  #....  ####.  #....  #....  #....
H  #...#  #...#  #...#  #####  #...#  #...#  #...#
J  ..###  ...#.  ...#.  ...#.  ...#.  #..#.  .##..
K  #...#  #..#.  #.#..  ##...  #.#..  #..#.  #...#
L  #....  #....  #....  #....  #....  #....  #####
M  #...#  ##.##  #.#.#  #.#.#  #...#  #...#  #...#
N  #...#  ##..#  #.#.#  #..##  #...#  #...#  #...#
P  ####.  #...#  #...#  ####.  #....  #....  #....
R  ####.  #...#  #...#  ####.  #.#..  #..#.  #...#
T  #####  ..#..  ..#..  ..#..  ..#..  ..#..  ..#..
U  #...#  #...#  #...#  #...#  #...#  #...#  .###.
V  #...#  #...#  #...#  #...#  #...#  .#.#.  ..#..
W  #...#  #...#  #...#  #.#.#  #.#.#  ##.##  #...#
X  #...#  #...#  .#.#.  ..#..  .#.#.  #...#  #...#
Y  #...#  #...#  .#.#.  ..#..  ..#..  ..#..  ..#..
3  ####.  ....#  ....#  .###.  ....#  ....#  ####.
4  #...#  #...#  #...#  #####  ....#  ....#  ....#
6  .###.  #....  #....  ####.  #...#  #...#  .###.
7  #####  ....#  ...#.  ..#..  .#...  .#...  .#...
9  .###.  #...#  #...#  .####  ....#  ....#  .###.
```

The real file stores this table as constant data. Later versions may add more fonts
(see `ROADMAP.md`); a new font must keep the same alphabet.
