Compare an observation against its neighbours (i.e. buddies) in a predefined square-box.

A minimum number of observations (_--n.buddy_) is required to be in the square-box and the range of elevations in the square-box must not exceed _--dz.buddy_ metres.

A loop over several buddy-check -applied sequentially- could be set (_--i.buddy_ specifies the number of iterations).

The buddy check compare the value _obs_ of the centroid observation against the averaged value in the square-box _avg_ .
Elevation differences are taken into account because all observations are reported to the elevation of the centroid observation before averaging (by assuming a linear vertical profile of temperature with a lapse rate of -0.0065 degC/m as defined in the ICAO international standard atmosphere).
The observation is flagged as suspect if the (absolute value of the) difference between _obs_ and _avg_ normalized by the standard deviation in the square-box is greater than a predefined threshold _--thr.buddy_. 

_--doit.buddy_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.buddy 1_); used AND not tested (_--doit.buddy 2_); or not used AND not tested (_--doit.buddy 0_). By default, if _--doit.buddy_ is not specified then all the observations will be tested.

