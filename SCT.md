Spatial Consistency Test (SCT) as described by Lussana et al. (2010).
The test may be executed in a loop (_--i.sct_).
The SCT is performed in a sub-domain (see [Geographical settings](https://github.com/metno/TITAN/wiki/geographical-settings).

A reference vertical profile of temperature is estimated by using the observations in the sub-domain. The temperature profile described by Frei (2014) is fitted to the observed values, provided that the number of observations is greater than _--n.sct_ and that the difference between the 95-percentile and the 5-percentile must be greater than _--dz.sct_. If those two conditions are not satisfied, then a linear temperature profile is fitted to the observations (


The SCT is based on Optimal Interpolation (OI) and the reference temperature profile is used to provide the prior temperature estimate (i.e. background) at observation locations, which might be regarded as a large scale temperature signal.





References:

* Frei, C., 2014. Interpolation of temperature in a mountainous region using nonlinear profiles and non‐Euclidean distances. International Journal of Climatology, 34(5), pp.1585-1605.

* Lussana, C., Uboldi, F. and Salvati, M.R., 2010. A spatial consistency test for surface observations from mesoscale meteorological networks. Quarterly Journal of the Royal Meteorological Society, 136(649), pp.1075-1088.