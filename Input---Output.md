IO Arguments:
-------------

* input_file. Text file with data in colums separated by ";"
  * lat,lon,elev,value (any order is accepted)
* (optional) in the case of more than one provider of observations, then use one file for each of them. The providers are assigned a label corresponding to its order in the list of input files: the provider of the observations in the mandatory input_file will be identified as provider, the provider of the first file specified in the "input.files" list will become provider "2" and so on)
  * --input.files input_file_provider2 input_file_provider3 ... 
* output_file. Text file with data in colums separated by ";" (same number of rows as input_file)
    * prid,lat,lon,elev,value,dqc,sct,rep

Note that in order to undergo the quality control, an observation must have all the metadata. Besides, the elevation must be in a predefined range (_--zmin_,_--zmax_).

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
