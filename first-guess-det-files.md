First-guess, deterministic version
==================================
The first-guess check against a single gridded field that is usually the output of a deterministic numerical model.

The command-line arguments required to read a netCDF file are described [here](https://github.com/metno/TITAN/wiki/Read_netCDF_files).

Three different types of predefined first-guess are available: meps, radar and surfex_T.
The combination of first-guess type and variable set the parameters used to read the netCDF file to some predefined values.
The table shows the correspondence between variables and first-guess type (_--fg.type_) on the command line.
Note that not all the combinations are possible or implemented yet.

| --fg.type | T | RR | RH | SD |
|:---------:|:-:|:--:|:--:|:--:|
| meps | yes | yes | yes | no |
| radar | no | yes | no | no |
| surfex_T | yes | no | yes | yes |

NOTE: the meps file we are referring to are of the type [meps_allmembers_extracted_2_5km_latest.nc](http://thredds.met.no/thredds/catalog/meps25files/catalog.html)

_--fg.type radar_, Radar-derived precipitation
----------------------------------------------
The radar-derived precipitation may be used as reference for data quality control.

Before using it as a reference, the radar data is quality checked:

* plausibility check. Check if values lie in the range of allowed values. Min=0 mm/h; Max=300 mm/h
* check for small and isolated clumps (patches) of connected cells with precipitation greater than a predefined threshold
  * threshold 0 mm/h. remove all the clumps made of less than 100 cells
  * threshold 1 mm/h. remove all the clumps made of less than 50 cells
* remove outliers. As a first step, transform the radar data values with a Box-Cox transformation (parameter is set to 0.5), so to reduce the risk to eliminate small-scale intense precipitation.Then, for each gridpoint, compute the average and standard deviation considering a square-box neighborhood of 51 x 51 cells (i.e., 25 cells on the right and 25 cells on the left). If the radar value at a gridpoint deviates from the average value more than 5 time the standard deviation, then radar gridpoint is not considered for subsequent elaborations.