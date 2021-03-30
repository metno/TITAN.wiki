
* `output_file`. Text file with data in colums separated by ";" (same number of rows as the sum of all input files)
    * prid,lat,lon,elev,value,dqc,sct,rep

Customization
-------------

It is possible to customize the IO by using optional command line arguments

* _--varname.lat_ name for the latitude variable (in/out)
* _--varname.lon_ name for the longitude variable (in/out) 
* _--varname.elev_ name for the elevation variable (in/out)
* _--varname.value_ name for the temperature variable (in/out)
* _--varname.opt_ additional optional variables to be written on the output (out)
* _--varname.prid_ name for the provider identifier (out)
* _--varname.dqc_ name for the data quality control flag (out)

**Note** the order of the columns in the output file is the same as the order of the columns in the first input file. The columns: _prid_, _dqc_ are added after the other columns in the output file.
In case one of the _--varname.opt_ columns is not available in the input file, then it appears after the other columns in the output file.

The separator used in the input file can be specified with _--separator_ , while the separator to use in the output file can be specified by _--separator.out_ .

The number of decimal digits for several parameters in the output file can be specified by using the command-line parameters:
* _--latlon.dig.out_ for the latitude and longitude.
* _--elev.dig.out_ for the elevation
*  _--value.dig.out_ for the observations

Abbreviations
-------------
* prid. identifier of the observation provider
* lat. latitude
* lon. longitude
* elev. elevation (m amsl)
* value. temperature value (degC)
* dqc. [data quality control code](Data-Quality-Control-codes)
