* **standard** run a test case for July, do 3 buddy-check iterations and 3 sct iterations (verbose mode):

  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv --month.clim 7 --i.sct 3 --i.buddy 3 -v --thr.sct 16 --eps2.sct 0.5
  ```

  Note that thr.sct and eps2.sct should be specified. If not, a warning is displayed and they are set to the default values of _--thr.sct 16_ and  _--eps2.sct 0.5_ (as in this example)

* **customize the standard run** use the --doit.clim option to skip the climatological test:

  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv --month.clim 7 --i.sct 3 --i.buddy 3 -v --thr.sct 16 --eps2.sct 0.5 --doit.clim 0
  ```
  
  Options similar to [--doit.clim](https://github.com/metno/TITAN/wiki/climatological-check) are available also for the other tests ([--doit.buddy](https://github.com/metno/TITAN/wiki/buddy-check), [--doit.sct](https://github.com/metno/TITAN/wiki/SCT), [--doit.dem](https://github.com/metno/TITAN/wiki/check-elevations-against-digital-elevation-model), [--doit.iso](https://github.com/metno/TITAN/wiki/isolated-observations)).

* **geographical information** run a test case using geographical information (digital elevation model and land area fraction) with:

  ```
  ./titan.R test/TA_2017121222.txt test/dqc_2017121222.txt -c --month.clim 12 -iS 3 -iB 3 -v --dem --dem.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_topo_topdown.nc --dem.fill --laf.sct --laf.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_laf_topdown.nc  --thr.sct 16 --eps2.sct 0.5
  ```
  The files with the geographical information are not provided in the repository.

* **asymmetrical SCT thresholds** run a test case using asymmetrical SCT thresholds with:

  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv -v --thrpos.sct 12 --thrneg.sct 5 --eps2.sct 0.5
  ```

  if observed minus Cross-Validation (CV) prediction is positive, then the threshold 12 will be used, otherwise (i.e. observation minus CVprediction negative) use the threshold 5.

* **customized provider ids** the provider ids can be specified by the user:
  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv -v --thrpos.sct 12 --thrneg.sct 5 --prid 6 --eps2.sct 0.5
  ```
  in this case the provider identifier will be set to 6 and not to 1 (as the default)

* **[SCT](https://github.com/metno/TITAN/wiki/SCT) for more than one observation provider**
  
  ```
  ./titan.R test/TA_2017121222.txt test/dqc_2017121222.txt --input.files test/TA_2017121222.txt -c --month.clim 12 -iS 3 -iB 3 -v --dem --dem.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_topo_topdown.nc --dem.fill --laf.sct --laf.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_laf_topdown.nc --thr.sct 16 21 --eps2.sct 0.5 1
  ```
  
  In this example, the same input file is used twice to simulate the case of two observation providers. The SCT uses two different thresholds _T^2_ , a value of _T^2=16_ is used for provider 1 and a value for _T^2=21_ for provider 2. The OI that is at the core of the SCT is also using two different value for the _eps2_ (i.e.,  ratio of observation error variance to background error variance), which means that the observations coming from the first provider are considered to be twice as much reliable that the ones coming from the second provider AND the observations of the second provider are assumed to be as reliable as the large scale background (_eps2_ equals to 1). As a result, the analysis will tend to stay closer to the observations of the first provider and they will be less likely flagged as suspect observations.

* **[SCT](https://github.com/metno/TITAN/wiki/SCT) for more than one observation provider**
 
  ```
  ./titan.R test/TA_2017121222.txt test/dqc_2017121222.txt --input.files test/TA_2017121222.txt -c --month.clim 12 -iS 3 -iB 3 -v --dem --dem.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_topo_topdown.nc --dem.fill --laf.sct --laf.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_laf_topdown.nc --thr.sct 16 21 --eps2.sct 0.5 1 --doit.sct 1 2
  ```
  
  same command line as the previous example, except that in this example the option --doit.sct 1 2 is specified. This modifies the behaviour of the test in the sense that the observations from the second provider are used in the test but not tested themselves (i.e., they cannot be flagged as suspects).

* **[coefficient of the observation representativeness](https://github.com/metno/TITAN/wiki/Coefficient-of-observation-representativeness)**
  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --input.files test/TA_2017072112.txt --spatconv -v --thrpos.sct 12 --thrneg.sct 5 --prid 6 11 --min.corep 0.9 1 --mean.corep 1 1.1 --max.corep 1.3 1.3
  ```

  in this example, the same input file is used twice to simulate the case of two observation providers and the identifier 6 is assigned to the first provider, while the identifier 11 is assigned to the second.
  The first provider (prid 6) will be assigned a set of coefficient of observation representativeness between 0.9 and 1.3, centered on the value of 1.
  The observations provided (prid 11) by the second provider are considered to be less representative of our truth, as a consequence we will assign to these observation higher coefficients in the interval of valued delimited by 1 and 1.3 and centered on 1.1.
   Note that: (i) it is possible to specify asymmetrical intervals, as in the case of provider 6; (ii) those observations that do not undergo the SCT will not have a value assigned (i.e., rep=NA).


