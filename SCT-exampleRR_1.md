run the test with:

```
./poseidon.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 16 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc --thr.buddy 2 --dz.buddy 1500 -iB 1 --dr.buddy 3000 --n.isol 0
```

The Figure shows the Oslofjørd region. The dots mark the observations that have not been flagged as suspect ones from the SCT, while the triangles mark the suspect observations.

![FigO1](https://github.com/metno/POSEIDON/blob/master/figs/poseidon_scthorz_it_01_subd00266.png)

The Figure shows the same observations in the Oslofjørd region, though as a scatterplot of background/analysis/CrossValidation(CV)analysis versus observations. 
The values reported are Box-Cox transformed.
The black dots/triangles refer to background (large scale) values.
The blue dots/triangles refer to CVanalysis.
The cyan dots/triangles refer to analysis.
The dots mark the (supposed) good observations, while the triangles show the suspect observations.

![FigO2](https://github.com/metno/POSEIDON/blob/master/figs/poseidon_sctm_it_01_subd00266.png)


