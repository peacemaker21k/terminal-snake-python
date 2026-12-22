# Terminal Snake Game (Python)

Based on the [Codezilla](https://youtu.be/NFqjO5z1jx0) tutorial.

A classic Snake game built in Python using `curses` and `random` to practice core programming fundamentals and game-loop logic.

## What It Demonstrates
- Game loop design and frame timing (`while True`, `win.timeout`)
- State management with nested lists (`[y, x]` coordinates)
- Wall and self-collision detection (`snake[1:]` slicing)
- Random food spawning with body-overlap checks
- Real-time terminal rendering and keyboard input via `curses`

## Stack
- Python 3
- `curses` (`windows-curses` on Windows)
- `random`