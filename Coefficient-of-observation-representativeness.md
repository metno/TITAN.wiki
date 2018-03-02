The Optimal Interpolation formulation we refer to is the one presented in the papers by Uboldi et al. (2008) and Lussana et al. (2010) and the concept of observation representativeness is strictly linked to the representativeness (or representativity) error (Lussana et al., 2010).
In the paper by Desroziers et al. (2005) the observation error is derived exactly in the same way.

In the OI used in TITAN, the observation error variance _varObs_ is assumed to be the same for all the observations located within the same box of the grid.
Once specified the value of _eps2.sct_ (i.e., the ratio of observation to background error variance), the value of _varObs_ is diagnosed as:

_varObs_ = mean( (_Obs_ - _Background_) * (_Obs_ - _Analysis_) )

where: _Obs_ is the observed value at a location; _Background_ is the background value computed at location by the SCT; _Analysis_ is the predicted value; mean indicates the average over all the observed value available at a particular observation time.

Consider the generic _j_ observation, its relative contribution to _varObs_ is considered a coefficient of representativeness for that observation _coRep_ and it can be written as:

_coRep(j)_ = (_Obs(j)_ - _Background(j)_) * (_Obs(j)_ - _Analysis(j)_)  / _varObs_

where the index _j_ has been reported to separate quantities evaluated at station locations from the global quantity _varObs_









References
----------

* Desroziers, G., Berre, L., Chapnik, B. and Poli, P., 2005. Diagnosis of observation, background and analysis‐error statistics in observation space. Quarterly Journal of the Royal Meteorological Society, 131(613), pp.3385-3396.

* Lussana, C., Uboldi, F. and Salvati, M.R., 2010. A spatial consistency test for surface observations from mesoscale meteorological networks. Quarterly Journal of the Royal Meteorological Society, 136(649), pp.1075-1088.

* Uboldi, F., Lussana, C. and Salvati, M., 2008. Three‐dimensional spatial interpolation of surface meteorological observations from high‐resolution local networks. Meteorological Applications, 15(3), pp.331-345.