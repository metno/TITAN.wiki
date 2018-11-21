Description
-----------
The puddle check has been developed for detecting observations where something strange is happening if compared with the majority of the neighboring observations.
It is particularly useful for precipitation and it is based on the application of an Optimal Interpolation scheme to the observed data that is used to find observations introducing weird patterns (e.g., _puddles_) in the analysis.
By analogy with a road with puddles here and there, this weird patterns are called _puddles_ .
Note that the observations flagged by the puddle check are not necessarily affected by gross measurement errors, rather they are probably too few to properly represent the small-scale process they are observing.

The OI is performed over a regular grid covering the spatial domain specified by the user in the general setup of TITAN. 
The grid is defined as a function of the station distribution.
The average distance ( _Dh_ , in km) between a station and its nearest _k_ station is obtained, given the actual station distribution.
A minimum value _Dhmin_ is pre-set for _Dh_ , such as to avoid too small values that would create problems in some regions if the station distribution is inhomogenous over the domain.
The grid resolution is set to _Dh_ divided by _k_ .

The first step is the definition of a threshold _thres_ (e.g., 0.1 mm). The threshold defines two events: _EveLT_ ''the observation has a value smaller than _thres_ '' ; _EveGE_ ''the observation has a value greater than _thres_ ''.
Focusing on one event, the continuous observations are transformed into binary observations, such as: _Yes_ where the event is observed and _No_ where the event is not observed.
The observational network is naturally divided into two subsets (i) the _Yes_ observations (ii) the _No_ observations.

As a second step, we aim at establishing whether at an arbitrary gridpoint the event is more likely to occur or not.
Two OIs are performed separately to compute the Integral Data Influences (IDIs) for the two subsets of observations.
The OI require the specification of _eps2_ (specified by the user) and _Dh_ (previously computed). 
The OIs return for each gridpoint two IDIs: _YesIDI_ and _NoIDI_ .
IF _YesIDI_ >= _NoIDI_ then the event is more likely to occur at that gridpoint and we have a _YesPoint_, otherwise if _YesIDI_ < _NoIDI_ the event is more likely to not occur at the gridpoint and we have a __NoPoint_ .

At this point we can perform the puddle check.
Patches of connected _YesPoint_ are detected and aggregated into one or more _YesClump(s)_ .
Each clump is characterized by the number of observations in it and if this number is less than a predefined threshold _n_ , then those observations are flagged as failing the puddle check.

The procedure is applied to _EveLT_ and _EveGE_ , separately, and it is possible to set two different thresholds, namely: ''n_lt'' and ''n_ge''.

It is possible to define more than one threshold _thres_ .
Then, for each _thres_ value it is possible to define the corresponding ''n_lt'' and ''n_ge'' values.


Parameters
----------

|  name  |   type  | comment |
|--------|---------|---------|
| puddle | logical | TRUE if the puddle check has to be done |
| i.puddle | numeric | number of iterations (e.g., 2 means that 2 puddle checks will be done, one after the other) |
| titan_path | character | path to the TITAN directory |
| dobs_k.puddle | numeric | _k_ number of nearest stations used to setup the OI grid | 
| Dh_min.puddle | numeric | _Dhmin_ minimum allowed value for the horizontal de-correlation length in the OI |
| eps2.puddle | numeric | parameter governing the OI used to calculate IDI. It should take a value close to 0 but not exactly 0 (e.g., 0.1). In a standard OI, this parameter is the ratio between the observation and the background error variances and it can be used to force the analysis to fit the observations almost exactly. The smallest the value, the more the IDI will try to be equal to 1 at station locations. As a drawback, a very small value (e.g., 0.0001) might introduce sharp gradients and IDI values greater than 1 in data dense areas. |
| thres.puddle | numeric, array | thresholds used to define events (same units of the specified variable). Each threshold defines two events: (1) observed precipitation is less than the threshold; (2) observed precipitation is greater or equal to the threshold. The thresholds are then used to transform the observations into _Yes_ and _No_ as described in the ''Description''. |
| n_lt.puddle | numeric, array | ''n_lt'' puddle check threshold(s) (see the Description) | 
| n_ge.puddle | numeric, array | ''n_ge'' puddle check threshold(s) (see the Description) | 





