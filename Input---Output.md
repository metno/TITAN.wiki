Arguments:

* input_file. 
  * text file, colums separated by ";"
    * names = lat,lon,elev,value (any order is accepted)
* output_file.
  * text file, colums separated by ";" (same number of rows as input_file)
    * names= prid,lat,lon,elev,value,dqc,sct,rep

Fields:
* prid. identifier of the observation provider
* lat. latitude
* lon. longitude
* elev. elevation (m amsl)
* value. temperature value (degC)
* dqc. [data quality control code](Data-Quality-Control-codes)
* sct. SCT returned value (i.e. (obs - CrossValidation_prediction)^2 / (VarObs+VarCV_pred) )
* rep. coefficient for the observation representativeness (relative to the other observations)
