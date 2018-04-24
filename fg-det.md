First-guess check
=================

Two different types of predefined first-guess are available:
* meps
* radar
The type _radar_ does make sense for precipitation only.

_--fg.type radar_, Radar-derived precipitation
----------------------------------------------
The radar-derived precipitation is used as reference for data quality control, though with some special measures.

First, the radar data are quality checked:
* plausibility check. Check if values lie in the range of allowed values. Min=0 mm/h; Max=300 mm/h
* check for small and isolated clumps (patches) of connected cells with precipitation greater than a predefined threshold
  * threshold 0 mm/h. remove all the clumps made of less than 100 cells
  * threshold 1 mm/h. remove all the clumps made of less than 50 cells
* remove outliers. For each gridpoint, compute the average and standard deviation considering a square-box neighborhood of 51 x 51 cells (i.e., 25 cells on the right and 25 cells on the left). If the radar value at a gridpoint deviates from the average value more than 5 time the standard deviation, then radar gridpoint is not considered for subsequent elaborations.
