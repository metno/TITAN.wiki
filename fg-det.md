!!!Page under construction!!! 
First-guess check, deterministic version
========================================
The first-guess check compares in-situ observations against a gridded field (e.g. the output of a deterministic numerical model).

Read the first guess field from a netCDF file as described [here](https://github.com/metno/TITAN/wiki/first-guess-det-files).

Extract the first-guess values at station locations by using a bilinear interpolation.
Note that temperature is adjusted for elevation differences between the station elevation and the digital elevation model.


Three possible ways to do it:

1. symmetric check (threshold for deviations _--thr.fg_ ) . An observation is flagged as "suspect" if:
  ```
  abs(observation - first_guess) > threshold
  ```

2. asymmetric check (threshold for positive deviations _--thrpos.fg_ ; threshold for negative deviations _--thrneg.fg_ ). An observation is flagged as "suspect" if:

  ```
  (observation - first_guess) > positive_deviation_threshold  OR  (first_guess - observations) > negative_deviation_threshold 
  ```

3. percentage check 

   by a threshold ( _--thrperc.fg_ ), where an observation is flagged as suspect if:

  ```
   abs((observation - first_guess) / first_guess) > percentage_threshold
  ```

   or by thresholds ( _--thrposperc.fg_ ; _--thrnegperc.fg_ ), where an observation is flagged as suspect if:
   
  ```
   observation - first_guess > 0 & abs((observation - first_guess) / first_guess) > percentage_threshold_positive
  ```

   or
   
  ```
   observation - first_guess < 0 & abs((observation - first_guess) / first_guess) > percentage_threshold_negative
  ```
