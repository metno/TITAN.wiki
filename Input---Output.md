IO Arguments:
-------------

* **input_file** (mandatory command line argument) Text file with data in columns separated by ";"
  * lat,lon,elev,value (any order is accepted). Note that the order of the columns in the output file is the same as it is in this input file.
* _optional_ **--input.files** input_file_provider2 input_file_provider3 ...  in the case of more than one provider of observations, then use one file for each of them. By default, the providers are labeled according to the order of the input files: the observation provider of the mandatory input_file will be identified as provider 1, the provider of the first file specified in the "input.files" list will become provider "2" and so on. It is possible to specify the labels the providers will get through the option **--prid** (see the examples [here](https://github.com/metno/TITAN/wiki/command-line-examples)).
* **output_file** (mandatory command line argument). Text file with data in colums separated by ";" (same number of rows as input_file)
    * prid,lat,lon,elev,value,dqc,sct,rep

Note that in order to undergo the quality control, an observation must have all the metadata. Besides, the elevation must be in a predefined range (_--zmin_,_--zmax_).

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
* _--varname.sct_ name for the spatial consistency test returned value (out)
* _--varname.rep_ name for the coefficient of representativeness (out)

**Note** the order of the columns in the output file is the same as the order of the columns in the first input file. The columns: _prid_, _dqc_, _sct_ and _rep_ are added after the other columns in the output file.
In case one of the _--varname.opt_ columns is not available in the input file, then it appears after the other columns in the output file.

The separator used in the input file can be specified with _--separator_ , while the separator to use in the output file can be specified by _--separator.out_ .

The number of decimal digits for several parameters in the output file can be specified by using the command-line parameters:
* _--latlon.dig.out_ for the latitude and longitude.
* _--elev.dig.out_ for the elevation
*  _--value.dig.out_ for the observations

Adjust the input data: add offsets and/or rescale
-------------------------------------------------

The observations can be adjusted by the user so to match the units of the first-guess fields. 
This might be useful if relative humidity is observed in the range 0-100% while the first-guess fields are in the range 0-1, for example.

The command line arguments to use are: _--input.offset_ , _--input.negoffset_ (offset sign) , _--input.cfact_ (correction factor) and _--input.negcfact_ (factor sign) . These arguments are numeric vectors as a different value can be specified for each observation provider.

The adjustment is:

```
adjusted_observation = observation * correction_factor* (-1)^sign(correction_factor) + 
                       offset * (-1)^sign(offset)
```

Abbreviations
-------------
* prid. identifier of the observation provider
* lat. latitude
* lon. longitude
* elev. elevation (m amsl)
* value. temperature value (degC)
* dqc. [data quality control code](Data-Quality-Control-codes)
* sct. SCT returned value (i.e. (obs - CrossValidation_prediction)^2 / (VarObs+VarCV_pred) )
* rep. coefficient for the observation representativeness (relative to the other observations)
