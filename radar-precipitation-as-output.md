It is possible to include in the output file the radar-derived precipitation values.
The command line must include the flag _--radarout_ . 
It is possible to specify the provider identifier assigned to the radar data _--radarout.prid_ .
Furthermore, it is possible to aggregate the radar data over a coarser grid _--radarout.aggfact_ .
The aggregation groups rectangular areas to create larger cells and the function used to aggregate the values is the mean [raster:aggregate](https://www.rdocumentation.org/packages/raster/versions/2.6-7/topics/aggregate). Examples of usage are reported [here](https://github.com/metno/TITAN/wiki/precipitation).

There are a few basic assumptions that must be taken into account:
1. the radar data must appear in the command line as the deterministic first-guess field
1. the ensemble of first-guess fields must be specified as it is used for the radar quality check

Note that the radar data undergoes a first quality checked, as described at [first-guess check](https://github.com/metno/TITAN/wiki/fg-det).

The procedure the radar data must follow before being considered reliable enough for the output is:
1. check that the radar-derived precipitation is higher than the first-guess ensemble median. In order to do that, the radar data are aggregated onto the grid of the first-guess ensemble.
1. remove patches of connected cells that are too small (probably clutter)
1. (optional) aggregate radar data onto a coarser grid. _--radarout.aggfact_ must be greater than 1, default is 3.
1. prepare list of valid radar-points onto the coordinate reference system chosen for the output
1. the radar data are written into the output file after the in-situ data, the information reported are: lat, lon, value, prid, dqcflag (set to 0), all the other fields are set to NAs.

Example
-------

```
  ./titan.R test/privateObs_20180326T07Z.txt /lustre/storeB/users/cristianl/scratch/titan/out_RR.txt -v --variable RR --input.files test/kdvh_Norway_wmo_2018032607.txt,test/kdvh_Norway_nowmo_nomet_2018032607.txt,test/kdvh_Norway_nowmo_met_2018032607.txt,test/smhi_Sweden_2018032607.txt -c --varname.elev elev,z,z,z,z --varname.value RR_1,RR_1,RR_1,RR_1,RR_1 --prid 9,1,2,6,4 --fg.file test/radar_utm33-1000_20180326_precipitation_amount_acc.nc --fg.t 201803260700 --fg.type radar --debug --debug.dir /lustre/storeB/users/cristianl/scratch/titan/ --fge.file test/meps_2_5km_20180326T00Z_precipitation_amount_acc.nc --fge.t 201803260700 --fge.type meps --vmin 0 --vmax 300 --steve --thres.steve 0.1 --fg --thrpos.fg 500 --thrneg.fg 0.1 --fge --sdmin.fge 0.1 --iqrmin.fge 0.1 --infsd.fge 5 --csd.fge 5 --ciqr.fge 3 --infiqr.fge 2 --radarout
  ```

1. Radar data in the surroundings of Oslo (read it, first DQC, re-project and aggregate -by averaging- it onto the "ensemble" grid). The radar data is shown as the shaded fields, while the dots mark the station location (independently of the availability of a precipitation measurement)
  ![FIG01](https://github.com/metno/TITAN/wiki/figs/radar_1_fgegrid.png)
1. Compare radar data with ensemble median, keep only radar values grater then the ensemble median ("ensemble" grid)
  ![FIG02](https://github.com/metno/TITAN/wiki/figs/radar_2_fgegrid.png)
  ![FIG03](https://github.com/metno/TITAN/wiki/figs/radar_vs_fgegq50.png)
1. remove patches of connected cells that are too small, aggregate radar data onto a coarser grid (aggfact is set to 3). The grid is in the original radar coordinate reference system.
  ![FIG04](https://github.com/metno/TITAN/wiki/figs/radar_3_fgegrid.png)
1. prepare list of valid radar-points in lat-lon
  ![FIG05](https://github.com/metno/TITAN/wiki/figs/radar_4_ll.png)



