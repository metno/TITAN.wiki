netCDF files are used for:
* the first-guess field (deterministic)
* the first-guess field (ensemble)
* the geographical parameters
  * the digital elevation model
  * the land-area fraction
* the meteorological variables used in the precipitation correction for wind-induced undercatch
  * two-meter air temperature
  * surface geopotential (proxy for the digital elevation model)
  * the wind speed OR the wind u,v components

To read a netCDF file, TITAN uses the R-library [ncdf4](https://cran.r-project.org/web/packages/ncdf4/index.html).
The function that reads the files is [nc4in](https://github.com/metno/TITAN/blob/master/titan.R)

How TITAN reads a netCDF file
------------------------------
For example, to read the firs-guess field (deterministic) the parameters required are:
* _--fg.file_ netCDF file name
* the [proj4](http://proj4.org/) string is used to define the coordinate reference system and it can be specified in one of those ways (mutually exclusive, presented in order of priority they get):
  1. _--proj4fg_ specify the proj4 string directly
  1. _--fg.proj4_var_ and _--fg.proj4_att_ read the proj4 string from the netCDF file: variable fg.proj4_var, attribute   
fg.proj4_att
* _--fg.varname_ variable name
* _--fg.ndim_ number of dimension for the specified variable
* _--fg.dimnames_ (character vector) with the names of variable dimensions
* _--fg.tpos_ (numeric) position of the time dimension in the vector fg.dimnames
* _--fg.etpos_ (numeric) position of the "ensemble member" dimension in the vector fg.dimnames (note that the example refers to the deterministic fielst-guess field but it could be read from an ensemble of fields)
* timestamp identifying the field to read from the netCDF file (format "YYYYMMDDHH00"). It could be specified in one of those two ways (presented in order of priority they get):
  1. _--timestamp_ (character) valid for all the netCDF files
  1. _--fg.t_ (character) valid only for the first-guess deterministic
* _--fg.e_ (numeric) ensemble member to read from the netCDF file
* _--fg.topdown_ (flag) turn the field upside-down. Sometimes useful.

Optional arguments:
* Adjust the field (if needed)
  ```
  adjusted(out) = offset * (-1)^sign(offset) + out * correction_factor* (-1)^sign(correction_factor)
  ``` 
  Where: offset = _--fg.offset_ , sign(offset) = _--fg.negoffset_ , correction_factor= _--fg.cfact_ and sign(correction_factor) = _--fg.negcfact_ . neg... = 0 for positive OR neg...=1 for negative . The need for the neg... command line arguments is probably a bug in the arg_parser I'm using or a misunderstanding of how it works.
* Precipitation-specific command line arguments:
  * _--fg.acc_ (flag) indicates that the variale in the netCDF file is an accumulated value, then the field for the timestep under consideration is obtained as the difference between two consecutive fields: the one corresponding to the specified time minus the one right before that.
* Temperature-specific notes:
  * _-fg.dem..._ when reading a temperature fields, the corresponding digital elevation model must be read too. In fact, the temperature on the fields refer to regular gridpoints while we are interested on temperature over the station points, so the temperature must be interpolated onto the station points. However, the reference elevation for the interpolated temperature usually does not match the station elevation so it is needed to adjust the interpolated temperature for the elevation difference. The adjusted temperature at the i-th station point is obtained as:
    ``` #Eq1
    adjusted_T(i) = T(i) + "--gamma.standard" * ( station_elevation(i) - dem_elevation(i) )
    ```
    where: T(i) is the interpolated temperature (bilinear interpolation) at the i-th station point; dem_elevation(i) is the interpolated elevation; --gamma.standard can be set by the user as a command line argument (default --0.0065 C/m); station_elevation(i) is the i-th station elevation. Note that sometimes the digital elevation model is not available, instead the "surface_geopotential" must be used (such as for numerical models). In this situations the geopotential height (above mean sea level) is obtained by dividing the geopotential by g=9.80665.

