IO Arguments:
-------------

* input_file. Text file with data in colums separated by ";"
  * lat,lon,elev,value (any order is accepted)
* (optional) in the case of more than one provider of observations, then use one file for each of them. The providers are assigned a label corresponding to its order in the list of input files: the provider of the observations in the mandatory input_file will be identified as provider, the provider of the first file specified in the "input.files" list will become provider "2" and so on)
  * --input.files input_file_provider2 input_file_provider3 ... 
* output_file. Text file with data in colums separated by ";" (same number of rows as input_file)
    * prid,lat,lon,elev,value,dqc,sct,rep

Note that in order to undergo the quality control, an observation must have all the metadata. Besides, the elevation must be in a predefined range (_--zmin_,_--zmax_).

Customization
-------------
It is possible to customize the IO by using optional command line arguments
* --varname.lat name for the latitude variable (in/out)
* --varname.lon name for the longitude variable (in/out) 
* --varname.elev name for the elevation variable (in/out)
* --varname.value name for the temperature variable (in/out)
* --varname.opt additional optional variables to be written on the output (out)
* --varname.prid name for the provider identifier (out)
* --varname.dqc name for the data quality control flag (out)
* --varname.sct name for the spatial consistency test returned value (out)
* --varname.rep name for the coefficient of representativeness (out)

Field description
-----------------
* prid. identifier of the observation provider
* lat. latitude
* lon. longitude
* elev. elevation (m amsl)
* value. temperature value (degC)
* dqc. [data quality control code](Data-Quality-Control-codes)
* sct. SCT returned value (i.e. (obs - CrossValidation_prediction)^2 / (VarObs+VarCV_pred) )
* rep. coefficient for the observation representativeness (relative to the other observations)
