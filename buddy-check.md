Compare an observation against its neighbours (i.e. buddies) in a predefined square-box.

A minimum number of observations (_--n.buddy_) is required to be available in the square-box and the range of elevations in the square-box must not exceed _--dz.buddy_ metres.

A loop over several buddy-check -applied sequentially- could be set (_--i.buddy_ specifies the number of iterations).

The buddy check compares the value _obs_ of the centroid observation against the averaged value in the square-box _avg_ .

In the case of temperature, elevation differences are taken into account because all observations are reported to the elevation of the centroid observation before averaging (by assuming a linear vertical profile of temperature with a lapse rate of -0.0065 degC/m as defined in the ICAO international standard atmosphere).

In the case of precipitation, the observed values are transformed with a Box-Cox transformation before undergoing the test. The parameter used in the Box-Cox transformation can be set with _--boxcox.lambda_ (default 0.5).

The observation is flagged as suspect if the (absolute value of the) difference between _obs_ and _avg_ normalized by the standard deviation in the square-box is greater than a predefined threshold _--thr.buddy_. 

_--doit.buddy_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.buddy 1_); used AND not tested (_--doit.buddy 2_); or not used AND not tested (_--doit.buddy 0_). By default, if _--doit.buddy_ is not specified then all the observations will be tested.

Example with Total Precipitation (RR)
-------------------------------------
run the test:

```
./titan.R test/RR1_privateObs_2017011104.txt ~/scratch/dqc.txt -c -v --debug --debug.dir /home/cristianl/scratch --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc --thr.buddy 2 --dz.buddy 1500
```

The next Figure shows the scatterplot of the mean values over a box of 6km-by-6km centred on each observation location versus the observed values. The red dots mark suspect observations. All the values are transformed using a Box-Cox transformation (by default, lambda=0.5):

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_buddy_mean.png)

In the next Figure, the scatterplot of the standard deviations over a box of 6km-by-6km centred on each observation location versus the observed value is shown. The red dots mark suspect observations.

![FigO2](https://github.com/metno/TITAN/wiki/figs/poseidon_buddy_sd.png)

