Spatial Consistency Test (SCT) as described by Lussana et al. (2010).
The SCT tests the likelihood of an observation given the values observed by the neighboring stations and it can be regarded as a sophisticated buddy-check.
The test could be executed in a loop (_--i.sct_).
The SCT could be performed independently over several sub-domains (see [Geographical settings](https://github.com/metno/TITAN/wiki/geographical-settings) ).

A reference vertical profile of temperature is estimated by using the observations in the sub-domain. The temperature profile described by Frei (2014) is fitted to the observed values, provided that the number of observations is greater than _--n.sct_ and that the difference between the 95-percentile and the 5-percentile must be greater than _--dz.sct_. If those two conditions are not satisfied, then a linear temperature profile is fitted to the observations (by assuming a linear vertical profile of temperature with a lapse rate of -0.0065 degC/m as defined in the ICAO international standard atmosphere).

The SCT is based on Optimal Interpolation (OI) and the reference temperature profile is used to provide the prior temperature estimate (i.e. background) at observation locations, which might be regarded as a large scale temperature signal.
The local scale signal is represented in the OI by means of a correlation function, which is a factorization of two exponential functions taking into account radial and vertical differences, respectively.
The distances are scaled by using a de-correlation lengths.
The vertical de-correlation length is fixed to _--Dver.sct_.
The radial (horizontal) de-correlation length depends on the observation density and it is set to the 10-percentile of the distribution of distances (minimum allowed value is _--DhorMin.sct_).
Optionally, the land area fraction may be used in the correlation function, so to decorrelate inland points from points along the coast (_--laf.sct_, _--laf.file_, _--proj4laf_ and _--lafmin.sct_).
The third parameter determining how local scale are represented in the OI is _--eps2.sct_, which is the ratio of observation error variance to background error variance (should be set to a value less than 1).
The OI provides the analysis _pred_ and the Cross-Validation analysis _CVpred_ values. This last value being the temperature estimate at an observation location obtained without using the observed value in that location.
Furthermore, the OI provides an estimate of the observation and Cross-Validation analysis errors _varObs_ and _varCVpred_ , repsectively.


The SCT can be written as:

(_obs_ - _CVpred_ )*2 / ( _varObs_ + _varCVpred_ ) > _T^2_

where the threshold _T^2_ is defined by _--thr.sct_ .


References
----------

* Frei, C., 2014. Interpolation of temperature in a mountainous region using nonlinear profiles and non‐Euclidean distances. International Journal of Climatology, 34(5), pp.1585-1605.

* Lussana, C., Uboldi, F. and Salvati, M.R., 2010. A spatial consistency test for surface observations from mesoscale meteorological networks. Quarterly Journal of the Royal Meteorological Society, 136(649), pp.1075-1088.