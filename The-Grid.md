# Welcome to The Grid!


## What is it?
It is a fully responsive jQuery-based grid library that will position your grid cells according to the spaces.
Cells may have different dimensions but The Grid will rearrange the order to avoid the blanks.

## How does it work?
It works with units. Each cell has a dimension given in units like 1, 2, 3 units per width and/or height.

1. The Grid will internally place the cells you provide in your HTML inside a matrix to check for the empty spaces.
2. Once the calculation is done The Grid will render the cells at the best position with absolute coordinates.
The absolute positioning will allow The Grid to animate the moves of the cells when sorting, filtering, or changing breakpoint.

