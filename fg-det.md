First-guess check, deterministic version
========================================
The first-guess checks in-situ observations against a single gridded field that is usually the output of a deterministic numerical model.

Read the first guess field from a netCDF file as described [here](https://github.com/metno/TITAN/wiki/first-guess-det-files).

Extract the first-guess values at station locations by using a bilinear interpolation. Note that temperature is adjusted for elevation differences between the station elevation and the digital elevation model.


Two possible ways to do it:

1. symmetric check (threshold for deviations _--thr.fg_ ) . An observation is flagged as "suspect" if:
  ```
  abs( observation - first_guess ) > threshold
  ```

2. asymmetric check ( threshold for positive deviations _--thrpos.fg_ ; threshold for negative deviations _--thrneg.fg_ ). An observation is flagged as "suspect" if:
  ```
  (observation - first_guess) > positive_deviation_threshold  OR  (first_guess - observations) > negative_deviation_threshold 
  ```