The TITAN Spatial Consistency Test (SCT) is described in the paper by Lussana et al. (2010).
The SCT tests the likelihood of an observation given the values observed by the neighboring stations and it can be regarded as a sophisticated buddy-check.
The test can be executed in a loop (_--i.sct_).
The SCT can be performed independently over several sub-domains (see [Geographical settings](https://github.com/metno/TITAN/wiki/geographical-settings) ).

In the case of temperature, a reference vertical profile of temperature is estimated by using the observations in the sub-domain. The temperature profile described by Frei (2014) is fitted to the observed values, provided that the number of observations is greater than _--n.sct_ and that the difference between the 95-percentile and the 5-percentile must be greater than _--dz.sct_. If those two conditions are not satisfied, then a linear temperature profile is fitted to the observations (by assuming a linear vertical profile of temperature with a lapse rate of -0.0065 degC/m as defined in the ICAO international standard atmosphere).

In the case of precipitation, the observed values are transformed with a Box-Cox transformation before undergoing the test. The parameter used in the Box-Cox transformation can be set with _--boxcox.lambda_ (default 0.5).

The SCT is based on Optimal Interpolation (OI) and the reference temperature profile is used to provide the prior temperature estimate (i.e. background) at observation locations, which might be regarded as a large scale temperature signal.
The local scale signal is represented in the OI by means of a correlation function, which is a factorization of two exponential functions taking into account radial and vertical differences, respectively.
The distances are scaled by using a de-correlation lengths.
The vertical de-correlation length is fixed to _--Dver.sct_.
The radial (horizontal) de-correlation length depends on the observation density and it is set to the 10-percentile of the distribution of distances (minimum allowed value is _--DhorMin.sct_).
Optionally, the land area fraction may be used in the correlation function, so to decorrelate inland points from points along the coast (_--laf.sct_, _--laf.file_, _--proj4laf_ and _--lafmin.sct_).
The third parameter determining how the local scales are represented in the OI is _--eps2.sct_, which is the ratio of observation error variance to background error variance and it should be set to a value smaller than 1.
Note that _--eps2.sct_ can also be a vector specifying the value to use for each observation provider, in this case the vector must have the same length of the number of observation providers otherwise only the first element of the vector will be used as a constant value for _ep2.sct_.
For example, if two providers are supplied to TITAN with _--eps.sct 0.5 1_ it means that the first provider has the ratio between variances that is half of the second, as a consequence the analysis will tend to say closer to the observed values provided by the first provider. 

The OI provides the analysis _pred_ and the Cross-Validation analysis _CVpred_ values. This last value being the temperature estimate at an observation location obtained without using the observed value at that location.
Furthermore, the OI provides an estimate of the observation and Cross-Validation analysis errors _varObs_ and _varCVpred_ , repsectively.


The SCT can be written as:

(_obs_ - _CVpred_ )*2 / ( _varObs_ + _varCVpred_ ) > _T^2_

where the threshold _T^2_ is defined by _--thr.sct_ and it can be specified as a global value or as a provider-dependent threshold through a vector of values of the same length of the observation providers.
In addition, it is possible to specify asymmetrical thresholds for the SCT: _--thrpos.sct_ values will be used when the CVresidual (i.e., _obs_ - _CVpred_) is positive; _--thrneg.sct_ when the CVresidual is negative. 
Analogously to _--thr.sct_, both _--thrpos.sct_ and _--thrneg.sct_ can be specified either as a single global value or as a vector of provider-dependent thresholds.

_--doit.sct_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.sct 1_); used AND not tested (_--doit.sct 2_); or not used AND not tested (_--doit.sct 0_). By default, if _--doit.sct_  is not specified then all the observations will be tested.

_--thr.sct_ and _--eps2.sct_ should be specified. If not, a warning is displayed and they are set to the default values of _--thr.sct 16_ and  _--eps2.sct 0.5_ .

Examples can be found [here](https://github.com/metno/TITAN/wiki/command-line-examples).

References
----------

* Frei, C., 2014. Interpolation of temperature in a mountainous region using nonlinear profiles and non‐Euclidean distances. International Journal of Climatology, 34(5), pp.1585-1605.

* Lussana, C., Uboldi, F. and Salvati, M.R., 2010. A spatial consistency test for surface observations from mesoscale meteorological networks. Quarterly Journal of the Royal Meteorological Society, 136(649), pp.1075-1088.