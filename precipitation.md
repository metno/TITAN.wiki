The strategy normally used is based on the specification of a deterministic first-guess field (e.g., radar-derived precipitation) and an ensemble of first-guess fields (e.g., numerical weather prediction output).
The plausibility test is adapted for precipitation.
The STEVE is used. The SCT is adapted for precipitation.

***Precipitation (corrected for the wind-induced undercatch) and radar-derived precipitation on the same file***

  ```
  ./titan.R test/privateObs_20180326T07Z.txt /lustre/storeB/users/cristianl/scratch/titan/out_RR.txt -v --variable RR 
--input.files test/kdvh_Norway_wmo_2018032607.txt,test/kdvh_Norway_nowmo_nomet_2018032607.txt,
test/kdvh_Norway_nowmo_met_2018032607.txt,test/smhi_Sweden_2018032607.txt 
-c --varname.elev elev,z,z,z,z --varname.value RR_1,RR_1,RR_1,RR_1,RR_1 --prid 9,1,2,6,4 
--timestamp 201803260700 --debug --debug.dir /lustre/storeB/users/cristianl/scratch/titan/ 
--fg.type radar --fg.file test/radar_utm33-1000_20180326_precipitation_amount_acc.nc 
--fge.type meps --fge.file test/meps_2_5km_20180326T00Z_test.nc 
--vmin 0 --vmax 300 
--steve --thres.steve 0.1 
--fg --thrpos.fg 500 --thrneg.fg 0.1 
--fge --sdmin.fge 0.1 --iqrmin.fge 0.1 --infsd.fge 5 --csd.fge 5 --ciqr.fge 3 --infiqr.fge 2 
--radarout 
--rr.wcor --rr.wcor.filesetup meps --rr.wcor.filemeps test/meps_2_5km_20180326T00Z_test.nc
  ```

* Daily precipitation

  ```
  ./titan.R ~/data/titan_day/netatmo_06to06_20180430.txt ~/data/out.txt -v --variable RR --input.files ~/data/titan_day/kdvh_Norway_nowmo_nomet_20180430.txt,~/data/titan_day/kdvh_Norway_nowmo_met_20180430.txt,~/data/titan_day/kdvh_Norway_wmo_20180430.txt,~/data/titan_day/fmi_Finland_wmo_20180430.txt,~/data/titan_day/fmi_Finland_nowmo_20180430.txt,~/data/titan_day/smhi_Sweden_06to06_20180430.txt --t2m.t 201804300000 --wind.t 201804300600 --varname.elev z,z,z,z,z,z,z --varname.value RR,RR,RR,RR,RR,RR,RR --prid 9,1,2,6,4,8,5 --config.file test/config_test_RR.R --ccrrt.tmin 2,2,-100,-100,-100,2,-100
  ```