# so_long

School 42 project · C · 2025

A small 2D tile game written in C with MiniLibX: collect every item, then reach the exit.

![so_long demo](docs/demo.gif)

## What it does

- Loads a level from a `.ber` text file, where each character is a wall, a floor tile, a collectible, the exit or the player.
- Rejects invalid levels with an explicit error: not rectangular, not enclosed by walls, wrong number of players or exits, no collectible, or an item the player cannot reach.
- Draws the level with sprites, moves the player on key presses and prints the move count in the terminal.

## Run it

Requires Linux with X11 development libraries (`libx11-dev`, `libxext-dev`), `cc` and `make`.

    make
    ./so_long maps/valid_map_simple2.ber

Move with `W` `A` `S` `D` or the arrow keys, quit with `Esc`.
