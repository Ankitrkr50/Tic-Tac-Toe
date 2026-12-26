# Tic-Tac-Toe

Early learning project (2021): a two-player Tic-Tac-Toe game written in C for the console.

Players take turns entering a square number (1–9); Player 1 plays X and Player 2 plays O. The game announces a win or a draw.

## Contents

- `main (1).c` — the game source.

## Building

The source uses `conio.h`/`getch()`, so it targets Windows/DOS-style compilers (e.g. Turbo C / MinGW) rather than standard POSIX toolchains.
