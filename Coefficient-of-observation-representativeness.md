[Good to know before the description begins: it is possible to manually set the coefficients to a provider-dependent value with the command line option _const.corep_ . Example provided [here](https://github.com/metno/TITAN/wiki/command-line-examples).]

The Optimal Interpolation formulation we refer to is the one presented in the papers by Uboldi et al. (2008) and Lussana et al. (2010) and the concept of observation representativeness is strictly linked to the representativeness (or representativity) error (Lussana et al., 2010). In spatial interpolation, the representativeness error is often the most significant component of the observation error.

The coefficient of representativeness for the j-th observation is indicated as _coRep(j)_ and it combines the direct estimate of the representativeness error obtained from the OI diagnostics with the prior assumptions about the reliability of the different sub-networks (or observation providers) building up the observing system.
The coefficient of observation representativeness is a strictly positive number.
A value of _coRep(j)_ equal to 1 means that the _j_ th observation representativeness is in line with the average observation representativeness of the whole set of observations.
A value of _coRep(j)_ less than 1 indicates that the _j_ th observation is a more accurate and precise representation of the truth (at the spatial scale studied) than the average observation representativeness.
On the other hand, a value of _coRep(j)_ greater than 1 indicates that the _j_ th observation is a less accurate and precise representation of the truth (at the spatial scale studied) than the average observation representativeness.

The estimation of _coRep(j)_ is a two-step process. 
In the first step, the _coRep(j)_ estimate from the OI a-posteriori diagnostic is obtained. However, this estimate is not robust because it is based on just one particular observation time so it is possible to have weird values in it. 
In the second step, the _coRep(j)_ value previously obtained is constrained within a range of reasonable values provided by the user, such as: _min.corep_, _mean.corep_ and _max.corep_. 
Note that the values of three parameters are dependent on the sub-network, such that the user can introduce its prior assumptions about the reliability associated to the different observation providers.

Example of usage are provided [here](https://github.com/metno/TITAN/wiki/command-line-examples).

Two-step estimation of _coRep(j)_
-----------------------------------

**First step** In the OI used in TITAN, the observation error variance _varObs_ is assumed to be the same for all the observations located within the same box of the grid.
 Once specified the value of _eps2.sct_ (i.e., the ratio of observation to background error variance), the value of _varObs_ is diagnosed as:
 
_varObs_ = mean( (_Obs_ - _Background_) * (_Obs_ - _Analysis_) )

where: _Obs_ is the observed value at a location; _Background_ is the background value computed at location by the SCT; _Analysis_ is the predicted value; mean indicates the average over all the observed value available at a particular observation time. _varObs_ characterizes the whole network of observations in terms of representativeness against the prescribed background.
 In the paper by Desroziers et al. (2005) the observation error is derived exactly in the same way.

Consider the generic _j_ observation, its relative contribution to _varObs_ is considered a coefficient of representativeness for that observation _coRep_ and it can be written as:

_coRep(j)_ = (_Obs(j)_ - _Background(j)_) * (_Obs(j)_ - _Analysis(j)_)  / _varObs_

where the index _j_ has been reported to separate quantities evaluated at station locations from the global quantity _varObs_.
The innovation (i.e., _Obs(j)_ - _Background(j)_) does not depend on the analysis. 
Usually the analysis would lie somewhere between the observed and the background values and the closer the analysis is to the observed value the smaller will become the contribution of the _j_ observation to _varObs_.
At representative station sites, the analysis should always be close to the observation.
On the other hand, where the representativeness of the station is poor, then the analysis tends to stay closer to the background value. 
Consider the case of a station _i_ located in a dense station area and suppose station _i_ is observing a value rather different from its neighbors, both the analysis and the background at location _i_ will stay closer to the areal average observed value, which is different from _Obs(i)_, thus _coRep(i)_ will be significantly higher than 1.

**Second step** Consider the set of all _coRep_ values (i.e., no distinction between providers), the empirical cumulative distribution is estimated and the percentile associated to each observation is computed.
All percentiles greater than 75% get the value of 75% and all percentiles smaller than 25% get the value of 25%.
In this way, each observation is associated to an index that is a sort of adjusted-Percentile that cut off the distribution tails.
For each observation provider, the user is allowed to specify the boundaries of the _coRep_ range of values (_min.corep_ and _max.corep_) and the mean _coRep_ value (_mean.corep_). The set of _coRep_ values is then constrained into the specified range of values according to the previously obtained adjusted-percentiles as:

If _Adjusted-Percentile of coRep(j)_ is less than 50%, then:

_coRep(j)_ = _min.corep_ + (_mean.corep_ - _min.corep_) * (_Adjusted-Percentile of coRep(j)_ - 25%) / (50% - 25%)

If _Adjusted-Percentile of coRep(j)_ is greater than 50%, then:

_coRep(j)_ = _mean.corep_ + (_max.corep_ - _mean.corep_) * (_Adjusted-Percentile of coRep(j)_ - 50%) / (75% - 50%)

Note that half of the observations will be assigned the _coRep_ values of the two extremes _min.corep_ and _max.corep_.

References
----------

* Desroziers, G., Berre, L., Chapnik, B. and Poli, P., 2005. Diagnosis of observation, background and analysis‐error statistics in observation space. Quarterly Journal of the Royal Meteorological Society, 131(613), pp.3385-3396.

* Lussana, C., Uboldi, F. and Salvati, M.R., 2010. A spatial consistency test for surface observations from mesoscale meteorological networks. Quarterly Journal of the Royal Meteorological Society, 136(649), pp.1075-1088.

* Uboldi, F., Lussana, C. and Salvati, M., 2008. Three‐dimensional spatial interpolation of surface meteorological observations from high‐resolution local networks. Meteorological Applications, 15(3), pp.331-345.