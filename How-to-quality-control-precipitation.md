The following command line performs the quality control of precipitation over thousand of observations in Scandinavia.

`./titan.R test/test_precipitation_obs_prid1.txt ~/data/out.txt --input.files test/test_precipitation_obs_prid2.txt,test/test_precipitation_obs_prid3.txt,test/test_precipitation_obs_prid5.txt,test/test_precipitation_obs_prid7.txt --varname.elev elev --varname.value value --config.file test/test_precipitation_01.cfg --prid 1,2,3,5,7 --fg.file test/test_precipitation_fg.nc --fge.file test/test_precipitation_fge.nc --dem.file test/dem.nc --t2m.file test/test_precipitation_fge.nc --t2m.demfile test/test_precipitation_fge.nc --prio.buddy_eve 1,1,100,1,1 --prio.buddy 1,1,100,1,1  --thrperc.fg 1000,1000,1,1000,1000 --eps2.sct 0.5,0.5,1,0.5,0.5 --const.corep 0.5,0.5,1,0.5,0.5 --n.cool 5,2,2,5,2,2,2,2,2,2,2,2 --radarout`

The observations comes from 5 different providers, which have been identified with the numbers ( _prid_ ): 1, 2, 3, 5, 7.
The observed values are stored in files e.g. [test/test_precipitation_obs_prid1.txt](https://github.com/metno/TITAN/blob/devel/test/test_precipitation_obs_prid1.txt).
The name of the elevation variable in the observation files is specified explicitly as _elev_ . 
The same is done for the "observed value" variable, which is set to _value_ .

The configuration file [test/test_precipitation_01.cfg](https://github.com/metno/TITAN/blob/devel/test/test_precipitation_01.cfg)  provides all the information to read the data and perform the tests.

The additional files provided contain the gridded fields used in the quality control procedure.
A deterministic first-guess (assumed to represent a radar-derived estimate of precipitation) is provided as _fg.file_ .
An ensemble of model realizations is also provided as an alternative first-guess as _fge.file_ .
A digital elevation model is provided for a small portion of the domain as _dem.file_ .
A temperature gridded field is provided as _t2m.file_ together with the associated digital elevation model _t2m.demfile_ . This way, it is possible to adjust the model temperatures (once extracted at station location) for elevation differences.


```
[1] "--> multi-core run, cores= 8"
[1] ">> TITAN <<"
[1] "number of observations= 11487"
[1] "  number of observations provider 1 = 97"
[1] "  number of observations provider 2 = 96"
[1] "  number of observations provider 3 = 10980"
[1] "  number of observations provider 5 = 210"
[1] "  number of observations provider 7 = 104"
[1] "+---------------------------------+"
[1] "test for no metdata, statistics over the whole dataset"
[1] "# observations lacking metadata and/or NAs= 6"
[1] "  # NAs                 = 6"
[1] "  # lon-lat missing (*) = 5"
[1] "  # z missing           = 1"
[1] "  # z out of range      = 0"
[1] "(*) or outside the specified box"
[1] "+---------------------------------+"
[1] "conversion of spatial coordinates"
[1] "+---------------------------------+"
[1] "read digital elevation model"
[1] "# stations with elevation derived from DEM= 0"
[1] "+---------------------------------+"
[1] "precipitation (in-situ) and temperature (field) cross-check (11)"
[1] "precipitaton and temperature  crosscheck"
[1] "temp thresholds = 1, 1, 1, 1, 1"
[1] "# suspect observations= 20"
[1] "+---------------------------------+"
[1] "Read deterministic first-guess"
[1] "Read radar and do the radar-DQC"
[1] " remove not plausible values"
[1] " remove small clumps"
[1] " remove outliers - time 1.2 secs"
[1] "+---------------------------------+"
[1] "Read ensemble first-guess"
[1] "fge sd(5,25,50,75,95-th)= 0.1, 0.1, 0.1, 0.1, 0.15"
[1] "time 0.5 secs"
[1] "+---------------------------------+"
[1] "test for no metdata (2nd round), statistics over the whole dataset"
[1] "# observations lacking metadata and/or NAs= 93"
[1] "  # NAs                 = 6"
[1] "  # lon-lat missing (*) = 92"
[1] "  # z missing           = 1"
[1] "  # z out of range      = 0"
[1] "(*) or outside the specified box"
[1] "+---------------------------------+"
[1] "check station elevations against digital elevation model (6)"
[1] "#stations with elevations too different from digital elevation model = 0"
[1] "+---------------------------------+"
[1] "plausibility test (2)"
[1] "min/max thresholds = 0 100"
[1] "# <min= 0"
[1] "# >max= 1"
[1] "# suspect observations= 1"
[1] "+---------------------------------+"
[1] "buddy_eve-check (13)"
[1] "priorities 1, 1, 100, 1, 1"
[1] "buddy_eve-check, iteration=1/event def: value less than 0.1/dqc param: thres=1rad=10000/time 1secs"
[1] "270 new suspect observations (#TOT prid1=0; prid2=0; prid3=270; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=1/event def: value less than 0.1/dqc param: thres=0.1rad=5000/time 1secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=270; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=1/event def: value less than 0.5/dqc param: thres=1rad=3000/time 1secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=270; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=1/event def: value less than 1/dqc param: thres=0.1rad=5000/time 1secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=270; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=1/event def: value less than 10/dqc param: thres=1rad=3000/time 1secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=270; prid5=0; prid7=0)"
[1] "buddy_eve-check, iteration=2/event def: value less than 0.1/dqc param: thres=1rad=10000/time 0.9secs"
[1] "68 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=2/event def: value less than 0.1/dqc param: thres=0.1rad=5000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=2/event def: value less than 0.5/dqc param: thres=1rad=3000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=2/event def: value less than 1/dqc param: thres=0.1rad=5000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=2/event def: value less than 10/dqc param: thres=1rad=3000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "buddy_eve-check, iteration=3/event def: value less than 0.1/dqc param: thres=1rad=10000/time 0.9secs"
[1] "0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=3/event def: value less than 0.1/dqc param: thres=0.1rad=5000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=3/event def: value less than 0.5/dqc param: thres=1rad=3000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=3/event def: value less than 1/dqc param: thres=0.1rad=5000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "  buddy_eve-check, iteration=3/event def: value less than 10/dqc param: thres=1rad=3000/time 0.9secs"
[1] "  0 new suspect observations (#TOT prid1=0; prid2=0; prid3=338; prid5=0; prid7=0)"
[1] "+---------------------------------+"
[1] "buddy-check (4)"
[1] "priorities 1, 1, 100, 1, 1"
[1] "buddy-check, iteration= 1 /time 1 secs"
[1] "#new suspect observations= 61 (#TOT prid1=0; prid2=0; prid3=61; prid5=0; prid7=0)"
[1] "buddy-check, iteration= 2 /time 0.9 secs"
[1] "#new suspect observations= 50 (#TOT prid1=0; prid2=0; prid3=111; prid5=0; prid7=0)"
[1] "buddy-check, iteration= 3 /time 0.9 secs"
[1] "#new suspect observations= 5 (#TOT prid1=0; prid2=0; prid3=116; prid5=0; prid7=0)"
[1] "buddy-check, iteration= 4 /time 0.9 secs"
[1] "#new suspect observations= 0 (#TOT prid1=0; prid2=0; prid3=116; prid5=0; prid7=0)"
[1] "+---------------------------------+"
[1] "first-guess check det (8)"
[1] "# observations that fail the first-guess check (det)= 133"
[1] "+---------------------------------+"
[1] "SCT (5)"
[1] " stn-by-stn iteration= 1 /#obs to check= 894 /time 0.2 secs"
[1] " stn-by-stn iteration= 2 /#obs to check= 303 /time 0.1 secs"
[1] " stn-by-stn iteration= 3 /#obs to check= 150 /time 0.1 secs"
[1] " stn-by-stn iteration= 4 /#obs to check= 80 /time 0 secs"
[1] " stn-by-stn iteration= 5 /#obs to check= 40 /time 0 secs"
[1] " stn-by-stn iteration= 6 /#obs to check= 22 /time 0 secs"
[1] " stn-by-stn iteration= 7 /#obs to check= 12 /time 0 secs"
[1] " stn-by-stn iteration= 8 /#obs to check= 8 /time 0 secs"
[1] "SCT, iteration= 1 /time 0.5 secs"
[1] "# suspect observations= 167 (prid1=0; prid2=1; prid3=166; prid5=0; prid7=0)"
[1] "+---------------------------------+"
[1] "cool test (15)"
[1] "cool test. iteration= 1 /time 1 mins"
[1] "# suspect observations= 275"
[1] "cool test. iteration= 2 /time 57.3 secs"
[1] "# suspect observations= 1"
[1] "cool test. iteration= 3 /time 59.5 secs"
[1] "# suspect observations= 0"
[1] "+---------------------------------+"
[1] "# isolated observations= 0"
[1] "+---------------------------------+"
[1] "summary:"
[1] " #  NAs, number of observations with no value (NAs)"
[1] " #  sus, number of suspicious observations or no-metadata"
[1] " # good, number of good observations"
[1] " NOTE for sus and good, the statistics consider only observations not NAs"
[1] "summary:"
[1] " #  NAs= 6"
[1] " #  sus= 1138 [10%]"
[1] " # good= 10343 [90%]"
[1] "--> summary provider 1"
[1] "  #  NAs= 0"
[1] "  #  sus= 9 [9%]"
[1] "  # good= 88 [91%]"
[1] "--> summary provider 2"
[1] "  #  NAs= 0"
[1] "  #  sus= 5 [5%]"
[1] "  # good= 91 [95%]"
[1] "--> summary provider 3"
[1] "  #  NAs= 6"
[1] "  #  sus= 1080 [10%]"
[1] "  # good= 9894 [90%]"
[1] "--> summary provider 5"
[1] "  #  NAs= 0"
[1] "  #  sus= 13 [6%]"
[1] "  # good= 197 [94%]"
[1] "--> summary provider 7"
[1] "  #  NAs= 0"
[1] "  #  sus= 31 [30%]"
[1] "  # good= 73 [70%]"
[1] "+---------------------------------+"
[1] "include radar-derived precipitation in the output file"
[1] "write the output file"
[1] "/home/cristianl/data/out.txt"
[1] "+---------------------------------+"
[1] "normal exit /time 3.4 mins"
```


Old Examples
------------

The strategy normally used is based on the specification of a deterministic first-guess field (e.g., radar-derived precipitation) and an ensemble of first-guess fields (e.g., numerical weather prediction output).
The plausibility test is adapted for precipitation.
The STEVE is used. The SCT is adapted for precipitation.

***Precipitation (corrected for the wind-induced undercatch) and radar-derived precipitation on the same file***

  `
  ./titan.R test/privateObs_20180326T07Z.txt /lustre/storeB/users/cristianl/scratch/titan/out_RR.txt -v --variable RR 
--input.files test/kdvh_Norway_wmo_2018032607.txt,test/kdvh_Norway_nowmo_nomet_2018032607.txt,test/kdvh_Norway_nowmo_met_2018032607.txt,test/smhi_Sweden_2018032607.txt -c --varname.elev elev,z,z,z,z --varname.value RR_1,RR_1,RR_1,RR_1,RR_1 --prid 9,1,2,6,4 --timestamp 201803260700 --debug --debug.dir /lustre/storeB/users/cristianl/scratch/titan/ --fg.type radar --fg.file test/radar_utm33-1000_20180326_precipitation_amount_acc.nc --fge.type meps --fge.file test/meps_2_5km_20180326T00Z_test.nc --vmin 0 --vmax 300 --steve --thres.steve 0.1 --fg --thrpos.fg 500 --thrneg.fg 0.1 --fge --sdmin.fge 0.1 --iqrmin.fge 0.1 --infsd.fge 5 --csd.fge 5 --ciqr.fge 3 --infiqr.fge 2 
--radarout --rr.wcor --rr.wcor.filesetup meps --rr.wcor.filemeps test/meps_2_5km_20180326T00Z_test.nc
  `

* Daily precipitation

  `
  ./titan.R ~/data/titan_day/netatmo_06to06_20180430.txt ~/data/out.txt -v --variable RR --input.files ~/data/titan_day/kdvh_Norway_nowmo_nomet_20180430.txt,~/data/titan_day/kdvh_Norway_nowmo_met_20180430.txt,~/data/titan_day/kdvh_Norway_wmo_20180430.txt,~/data/titan_day/fmi_Finland_wmo_20180430.txt,~/data/titan_day/fmi_Finland_nowmo_20180430.txt,~/data/titan_day/smhi_Sweden_06to06_20180430.txt --t2m.t 201804300000 --wind.t 201804300600 --varname.elev z,z,z,z,z,z,z --varname.value RR,RR,RR,RR,RR,RR,RR --prid 9,1,2,6,4,8,5 --config.file test/config_test_RR.R --ccrrt.tmin 2,2,-100,-100,-100,2,-100
  `