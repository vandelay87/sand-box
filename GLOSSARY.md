# sand-box

A falling-sand toy: visitors drop sand on a canvas and watch it pile up.

## The board

**Board**:
The grid of cells the simulation runs on, drawn to the canvas. The code calls the grid itself `grid`.
_Avoid_: playground, screen

**Cell**:
One square of the board's grid, 6 px across. A cell is either empty or holds one grain.
_Avoid_: pixel, tile

**Grain**:
One unit of sand, filling exactly one cell.
_Avoid_: particle, pixel

## Dropping sand

**Brush**:
The square of cells, 6 across, that one press or drag step fills with grains around the pointer.
_Avoid_: cursor, stamp

## The simulation

**Frame**:
One step of the simulation: every grain in the active region moves at most one cell, then the board is redrawn.
_Avoid_: tick

**Settling**:
How a grain moves in a frame: straight down if the cell below is empty, otherwise diagonally down, trying a random side first and then the other, otherwise it stays. A grain on the floor never moves.
_Avoid_: gravity, physics

**Active region**:
The smallest rectangle holding every grain, plus a one-cell margin. Only it is processed each frame; dropping sand resets it to the whole board. It covers resting grains too, so it only shrinks to the top-left corner once the board is empty.
_Avoid_: bounds, dirty rect
