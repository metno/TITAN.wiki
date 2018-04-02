Check for dry observations by comparing against a first guess field from radar data
===================================================================================

Example. Run the test:

```
./poseidon.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 -iB 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 9 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc
```

The Figure shows a scatterplot of first-guess values extracted at observation points against observations and the red dots mark the suspect observations (i.e. dry observations while the first-guess is measuring/estimating precipitation):

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_fg.png)


The Figure shows a subregion over Norway, the symbols mark observation points: the blue circles are observations measuring precipitation (''wet''); the gold squares are observations not measuring precipitation (''dry'') and the red triangles are dry observations that have been flagged as suspect by the test. The colours shows the first-guess field (i.e. radar-derived precipitation 1km-by-1km  of grid spacing), where the purple shades indicate light precipitation and blue shades indicate heavy precipitation.

![FigO2](https://github.com/metno/TITAN/wiki/figs/poseidon_fg_92.png)