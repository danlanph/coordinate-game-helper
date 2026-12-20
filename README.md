# Coordinate Guessing Game

## How to play

1. Player 1 picks a coordinate `(x,y)` on the 2D grid `0 <= x, y <= 100` where `x` and `y` are whole numbers.
2. Player 2 attempts to guess the coordinate 
3. Player 1 provides the [Manhattan Distance](https://en.wikipedia.org/wiki/Taxicab_geometry) between the guessed coordinate and the coordinate player 1 picked
4. Repeat steps 2 and 3 until the Manhattan Distance is 0 (i..e the coordinate has been guessed)

## What does the app do?

The app allows you specify a guessed coordinate and the Manhattan distance away. It will then show you all possible coordinates. It allows you to specify multiple guesses.