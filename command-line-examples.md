* run a test case for July, do 3 buddy-check iterations and 3 sct iterations (verbose mode):

  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv --month.clim 7 --i.sct 3 --i.buddy 3 -v
  ```

* run a test case using geographical information (digital elevation model and land area fraction) with:

  ```
  ./titan.R test/TA_2017121222.txt test/dqc_2017121222.txt -c --month.clim 12 -iS 3 -iB 3 -v --dem --dem.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_topo_topdown.nc --dem.fill --laf.sct --laf.file /lustre/storeB/project/metkl/klinogrid/geoinfo/meps_gmted2010_1km_laf_topdown.nc
  ```

* run a test case using asymmetrical SCT thresholds with:

  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv -v --thrpos.sct 12 --thrneg.sct 5
  ```

  if observed minus Cross-Validation (CV) prediction is positive, then the threshold 12 will be used, otherwise (i.e. observation minus CVprediction negative) use the threshold 5.

* the provider ids can be specified by the user:
  ```
  ./titan.R test/TA_2017072112.txt test/dqc_2017072112.txt --spatconv -v --thrpos.sct 12 --thrneg.sct 5 --prid 6
  ```
  in this case the provider identifier will be set to 6 and not to 1 (as the default)

* **coefficient of the observation representativeness** [**TODO**]
