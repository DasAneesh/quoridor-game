# Quoridor

> **Type the Way · Block the Path**

A complete, single-file web implementation of the classic abstract strategy board game **Quoridor**. No build step, no dependencies — just open `index.html` in a browser and play.

Play locally against a friend (hot-seat) or take on a built-in heuristic AI.

## How to play

Each player has a pawn on opposite sides of a 9×9 board and a supply of 10 walls. On your turn you do **one** of two things:

- **Move** your pawn one square (up/down/left/right) toward the opposite side.
- **Place a wall** to lengthen your opponent's route.

The first pawn to reach the far edge wins.

### Rules in this version

- **Movement** — one orthogonal step per move.
- **Jumps** — if your opponent is right next to you, you may jump straight over them. If a wall or the board edge is directly behind them, you may instead step diagonally around them.
- **Walls** — each wall is 2 tiles long and snaps into the grooves between cells. Walls block movement but **can never completely seal a player off** — the game runs a path check (breadth-first search) and rejects any wall that would trap a pawn with no route to its goal.
- Walls may not **overlap** or **cross** each other.
- You have **10 walls**; use them wisely.

### Controls

| Action | How |
| --- | --- |
| Move your pawn | Click a pulsing green dot |
| Preview a wall | Hover a groove between cells (orange = legal, red = illegal) |
| Place a wall | Click the previewed groove |
| Undo | **Undo** button (steps back past the computer's reply in AI mode) |
| Restart | **New Game** button |
| Switch opponent | Toggle **2 Players** / **vs Computer** |

## Running it

It's a static file with zero dependencies:

```sh
# Option 1: just open it
start index.html        # Windows
open index.html         # macOS

# Option 2: serve it (any static server works)
python -m http.server 8099
# then visit http://localhost:8099
```

## The AI

The "vs Computer" opponent uses a lightweight heuristic:

- It computes shortest-path distances to each goal with a BFS distance field.
- It normally walks its own shortest path.
- When you're closer to winning, it searches every legal wall placement and picks the one that lengthens *your* route the most while costing its own route the least.

It plays a solid beginner-to-intermediate game without any heavy search.

## Project structure

```
.
├── index.html   # the entire game — markup, styles, and logic
└── README.md
```

Everything lives in [`index.html`](index.html): the board rendering, game rules, wall validation, jump logic, and AI.

## License

No license specified yet — all rights reserved by default. Open an issue if you'd like one added.
