First-guess check
=================

Two different types of predefined first-guess are available:
* meps
* radar

Radar-derived precipitation
---------------------------
data quality control

* plausibility check. Check if values lie in the range of allowed values. Min=0 mm/h; Max=300 mm/h
* check for small and isolated clumps (patches) of connected cells with precipitation greater than a predefined threshold
  * threshold 0 mm/h. remove all the clumps made of less than 100 cells
  * threshold 1 mm/h. remove all the clumps made of less than 50 cells
* remove outliers. Check for outliers in square boxes of 51km by 51km
