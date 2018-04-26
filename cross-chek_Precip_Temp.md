The in-situ precipitation observations are tested and if the temperature (extracted from a gridded dataset) is less than a predefined provider-dependent threshold, then the precipitation observations are flagged as suspicious.
This test can be useful to remove precipitation from non-heated raingauges, for example.

Command line arguments:
* _--ccrrt_ flag to indicate that the user requests the crosscheck
* _--ccrrt.tmin_ numeric vector with the threshold temperatures values (in Celsius degrees)

The temperature gridded dataset and the corresponding digital elevation model (or equivalent, such as the surface geopotential field) are passed to the dataset by the arguments _--t2m..._ and _--t2m.dem..._ .
See the section on how TITAN read netCDF files [here](https://github.com/metno/TITAN/wiki/Read_netCDF_files).

