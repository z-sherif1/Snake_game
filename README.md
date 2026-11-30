# Snake Game

A classic Snake game in Python and Pygame, written with object-oriented code.

## Features
- Snake movement with the arrow keys (it cannot reverse into itself)
- Random food placement
- Score display and speed setting
- Game over on hitting a wall or itself
- On the game over screen: R restarts, Esc quits

## Tech stack
Python, Pygame

## Project structure
- `main.py` entry point
- `game.py` game loop, input, collisions
- `snake.py`, `food.py` game objects
- `render.py` drawing
- `config.py` colors, block size, speed, window size (640x480)
- `assets/` background image

## Run

```bash
pip install pygame
python main.py
```
