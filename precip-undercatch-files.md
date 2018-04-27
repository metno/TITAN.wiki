Adjust precipitation in-situ observations for the wind-induced loss.
The procedure requires a digital elevation model (or a surface geopotential field) and the gridded fields of: 2m temperature, 10m wind speed (or its x and y components).
The digital elevation model must be passed as input so to make the temperature adjustments for elevation differences possible.

The gridded field and the digital elevation model are passed as netCDF files, so the general way to read them is described [here](https://github.com/metno/TITAN/wiki/Read_netCDF_files).
However, in this case the command-line arguments start with (insted of using _--fg..._ as in the reference page on how to read the netCDF files): 
* _--t2m..._ for the temperature file 
* _--t2m.dem..._ for the digital elevation model 
* _--wind..._ for the wind speed. If _--windspeed.varname_ is specified than it is assumed that the variable in the netCDF file is the windspeed, otherwise the _--u.varname_ (x-component of the wind) and _--v.varname_ (y-component) must be specified (or the TITAN crashes).

The specification of all the command-line arguments can be a tedious operation, there is a shortcut if you are using meps netCDF files.
* use the command-line argument _--rr.wcor.filesetup meps_
* use the command-line argument _--rr.wcor.filemeps your_filename.nc_

TITAN assumes you are using a meps file, the netCDF parameters will be set accordingly and both the temperature, the surface geopotential and the x-y wind components will be read from "your_filename.nc".
NOTE: the meps file we are referring to are of the type [meps_allmembers_extracted_2_5km_latest.nc](http://thredds.met.no/thredds/catalog/meps25files/catalog.html)