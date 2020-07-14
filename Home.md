Welcome to the yaMazeImp wiki!

Mazes, implemented mainly in Python 3.  More things are coming, including some examples, but I need to make some sense out of the git documentation.

14 July 2020
1. Added theta mazes. -- A theta maze is a circular or polar maze.  There are two kinds, those with a single cell at the pole, and those with wedges that meet at the pole.  Neighbors may be latitudinal (either clockwise or counterclockwise) or longitudinal (inward towards the pole or outward away from the pole).  A cell may have several outward neighbors.
2. Python modules: `polar_cell.py`, `polar_grid.py`, `layout_plot_polar.py`
3. Python script: `polar_demo.py` -- This script creates one each of two kinds of theta mazes, using the first-entry Aldous-Broder algorithm.

Eric