Check for suspect precipitation in-situ observations by cross-checking with temperature data extract from a gridded field.
Together with the temperature field, a digital elevation model must be passed as input so to make the temperature adjustments for elevation differences possible.

The temperature field and the digital elevation model are passed as nnetCDF files, so the general way to read them is described [here](https://github.com/metno/TITAN/wiki/Read_netCDF_files).
However, in this case the command-line arguments start with _--t2m..._ for the temperature file and _--t2m.dem..._ for the digital elevation model (insted of using _--fg..._ as in the reference page on how to read the netCDF files).

The specification of all the command-line arguments can be a tedious operation, there is a shortcut if you are using meps netCDF files.
* use the command-line argument _--ccrrt.filesetup meps_
* use the command-line argument _--ccrrt.filemeps your_filename.nc_

TITAN assumes you are using a meps file, the netCDF parameters will be set accordingly and both the temperature and the digital elevation model (actually, the surface geopotential) will be read from "your_filename.nc".
NOTE: the meps file we are referring to are of the type [meps_allmembers_extracted_2_5km_latest.nc](http://thredds.met.no/thredds/catalog/meps25files/catalog.html)