* **standard run for temperature** run a test for 2018-03-26 08:00 UTC. In detail: 5 input files provided (one for each of the observation provider); the provider identifier code is set by the user with _--prid_ ; the output is saved in ''~/data/out.txt''; the elevation variable has different names in the files, those names are specified by _--varname.elev_ ; the variable is temperature, which is the default for _--variable_ and the variable name in the input files is specified by _--varname.value_ ; verbose mode:

  ```
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 -v
  ```

* **customize the standard run** use the --doit.clim option to skip the climatological test for the provider "privateObs":

  ```
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 -v --month.clim 3 --i.sct 3 --i.buddy 3 --thr.sct 16 --eps2.sct 0.5 --doit.clim 0,1,1,1,1
  ```
  
  Options similar to [--doit.clim](https://github.com/metno/TITAN/wiki/climatological-check) are available also for the other tests ([--doit.buddy](https://github.com/metno/TITAN/wiki/buddy-check), [--doit.sct](https://github.com/metno/TITAN/wiki/SCT), [--doit.dem](https://github.com/metno/TITAN/wiki/check-elevations-against-digital-elevation-model), [--doit.iso](https://github.com/metno/TITAN/wiki/isolated-observations), [--doit.steve], [--doit.fg], [--doit.fge] ).

* **Temperature** run a test for 2018-03-26 08:00 UTC. The input files are the same as in the previous example. The geographical information used are the digital elevation model (dem) and the land\_area\_fraction (laf). The check against a deterministic first-guess is performed and the first guess is the member0 of the MEPS high-resolution NWP model, an observation is flagged as suspect if it deviates more than 30 Celsius degree from the first-guess field. The check agasinst an esemble of first-guesses is performed, MEPS is the ensemble NWP used and an observation is flagged as a suspect one: (i) if it deviates from the ensemble mean for more than 5 times the inflated MEPS standard deviation or (ii) if it deviates for more than 1.5 times the inflated inter-quartile range, in both checks the inflaction factor for the ensemble spread is 1.5. 

  ```
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt -v --variable T --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 --fg.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fg.t 201803260800 --fg.type meps --fg.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --debug --debug.dir ~/scratch --fge.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fge.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --fge.t 201803260800 --fge.type meps --dem.file test/dem.nc --dem.varname altitude --proj4dem "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.file test/laf.nc --laf.varname land_area_fraction --proj4laf "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.sct --dem --dem.fill --fg --thr.fg 30 --fge --infsd.fge 1.5 --infiqr.fge 1.5 --usefge.sct
  ```

In the example, the SCT is performed with the default threshold.
For _asymmetrical SCT thresholds_ use _--thrpos.sct_ and _--thrneg.sct_ . If observed minus Cross-Validation (CV) prediction is positive, then thrpos.sct is used, otherwise (i.e. observation minus CVprediction negative) use the thrneg.sct.


* **Temperature and [SCT](https://github.com/metno/TITAN/wiki/SCT) for more than one observation provider**
  
  ```
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt -v --variable T --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 --fg.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fg.t 201803260800 --fg.type meps --fg.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --debug --debug.dir ~/scratch --fge.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fge.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --fge.t 201803260800 --fge.type meps --dem.file test/dem.nc --dem.varname altitude --proj4dem "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.file test/laf.nc --laf.varname land_area_fraction --proj4laf "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.sct --dem --dem.fill --fg --thr.fg 30 --fge --infsd.fge 1.5 --infiqr.fge 1.5 --usefge.sct --thr.sct 4,36,16,24,16 --eps2.sct 1,0.1,0.5,0.5,0.5 
  ```
  
  In this example, the SCT uses different thresholds _T^2_ for the different providers, a value of _T^2=4_ is used for provider 9 (privateObs\_20180326T08Z.txt), _T^2=36_ for provider 1 (kdvh_Norway_wmo\_2018032608.txt) and so on. 
The OI that is at the core of the SCT is also using different values for _eps2_ (i.e.,  ratio of observation error variance to background error variance), which means that the observations coming from the provider 1 are considered to be ten times more reliable that the ones coming from the provider 9, for example. The observations from provider 9 are assumed to be as reliable as the large scale background (_eps2_ equals to 1). As a result, the analysis will tend to stay closer to the observations of provider 1 and they will be less likely flagged as suspect observations.
Note than the option _--doit.sct_ can be used to further control the SCT behaviour depending on the observation provider.

* **[coefficient of the observation representativeness](https://github.com/metno/TITAN/wiki/Coefficient-of-observation-representativeness)**
  ```
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt -v --variable T --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 --fg.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fg.t 201803260800 --fg.type meps --fg.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --debug --debug.dir ~/scratch --fge.file test/meps_2_5km_20180326T00Z_air_temperature_2m.nc --fge.demfile test/meps_2_5km_20180326T00Z_surface_geopotential.nc --fge.t 201803260800 --fge.type meps --dem.file test/dem.nc --dem.varname altitude --proj4dem "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.file test/laf.nc --laf.varname land_area_fraction --proj4laf "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.sct --dem --dem.fill --fg --thr.fg 30 --fge --infsd.fge 1.5 --infiqr.fge 1.5 --usefge.sct --thr.sct 4,36,16,24,16 --eps2.sct 1,0.1,0.5,0.5,0.5 --min.corep 1,0.2,0.5,0.5,0.5 --mean.corep 1.5,1,1.1,1.1,1.1 --max.corep 2,1.1,1.5,1.5,1.5 
  ```

  The first provider (prid 9) will be assigned a set of coefficient of observation representativeness between 1 and 2, centered on the value of 1.5.
  The observations provided 1 are considered to be more representative of our truth, as a consequence we will assign to these observation smaller coefficients in the interval between 0.2 and 1.1 and centered on 1.
   Note that: (i) it is possible to specify asymmetrical intervals; (ii) those observations that do not undergo the SCT will not have a value assigned (i.e., rep=NA).

* **Relative humidity** run a test for 2018-03-26 08:00 UTC. The configuration is the same as in the previous example. The modifications are that for RH the digital elevation models for the first guesses is not required (no elevation adjustment; only the bilinear interpolation is used to extract values from the model space to the observation space). The plausibility test has different thresholds (the default ones are for temperature). The SCT threshold is set to 8.

  ```
./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt -v --variable RH --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value UU,UU,UU,UU,UU --prid 9,1,2,6,4 --fg.type meps --fg.file test/meps_2_5km_20180326T00Z_relative_humidity_2m.nc --fg.t 201803260800 --debug --debug.dir ~/scratch --fge.type meps --fge.file test/meps_2_5km_20180326T00Z_relative_humidity_2m.nc --fge.t 201803260800 --dem.file test/dem.nc --dem.varname altitude --proj4dem "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.file test/laf.nc --laf.varname land_area_fraction --proj4laf "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06" --laf.sct --dem --dem.fill --fg --thr.fg 50 --fge --infsd.fge 1.5 --infiqr.fge 1.5 --usefge.sct --thr.sct 8 --vmin 0 --vmax 100 
  ```


