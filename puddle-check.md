The puddle check has been developed for detecting observations where something strange is happening if compared with the majority of the neighboring observations.
It is particularly useful for precipitation and it is based on the application of an Optimal Interpolation scheme to the observed data that is used to find observations introducing weird patterns (e.g., _puddles_) in the analysis.
By analogy with a road with puddles here and there, this weird patterns are called _puddles_ .
Note that the observations flagged by the puddle check are not necessarily affected by gross measurement errors, rather they are probably too few to properly represent the small-scale process they are observing.

The OI is performed over a regular grid, which is defined ...

The first step is the definition of an event (e.g., observed precipitation greater than 0.1 mm), then the continuous observations are transformed into binary observations, such as: _Yes_ where the event is observed and _No_ where the event is not observed.
The observational network is naturally divided into two subsets (i) the _Yes_ observations (ii) the _No_ observations.

As a second step, we aim at establishing whether at an arbitrary gridpoint the event is more likely to occur or not.
Two OIs are performed separately to compute the Integral Data Influences (IDIs) for the two subsets of observations.
As a result, for each gridpoint there are two IDIs: _YesIDI_ and _NoIDI_ .
IF _YesIDI_ >= _NoIDI_ then the event is more likely to occur at that gridpoint and we have a _YesPoint_, otherwise if _YesIDI_ < _NoIDI_ the event is more likely to not occur at the gridpoint and we have a __NoPoint_ .

At this point we can perform the puddle check.
Patches of connected _YesPoint_ are detected and aggregated into one or more _YesClump(s)_ and patches of connected _NoPoint_ are detected and aggregated into _NoClump(s)_ .
Each clump is characterized by _n_ the number of observations contained in it.





, that is: in the case of only the set of _1_ observations is used and in the case of or the _0_ observations are considered.
