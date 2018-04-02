Isolated event test (STEVE) both over and under multiple thresholds
===================================================================

Check for isolated dry observations
-----------------------------------
Example. Run the test:

```
./poseidon.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 -iB 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 9 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc
```
The Figure shows a subregion on the Norwegian west-coast, the symbols mark observation points: the blue circles are observations measuring precipitation (''wet''); the gold squares are observations not measuring precipitation (''dry'') and the red triangles are dry observations that have been flagged as suspect by the test.

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_dry_343.png)


Check for isolated wet observations
-----------------------------------

Example. Run the test:

```
./poseidon.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 -iB 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 9 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc
```
The Figure shows a subregion on the Norwegian west-coast, the symbols mark observation points: the blue circles are observations measuring precipitation (''wet''); the gold squares are observations not measuring precipitation (''dry'') and the cyan triangles are wet observations that have been flagged as suspect by the test.

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_wet_1754.png)