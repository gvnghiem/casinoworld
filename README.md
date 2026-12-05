# casinoworld
Match 3 puzzle game with casino chips. A single self-contained HTML file (canvas + WebAudio, no build step).

## Play
Open `index.html` in a browser. Swipe a chip, or tap two neighbors, to swap.

## Explosives
Each blast is a square plus one space up, down, left and right.

| Match | Explosive | Square | Spaces |
|---|---|---|---|
| 4 | Firecracker | 1x1 | 5 |
| 5 | Firecracker pack | 3x3 | 13 |
| 6 | Bomb | 5x5 | 29 |
| 7+ | TNT barrel | 7x7 | 53 |

L and T shapes count by total chips. Tap an explosive to set it off, or swap two for a bigger blast.

## Levels
Collect the target chips within the move limit. Leftover moves turn into bonus firecrackers.
