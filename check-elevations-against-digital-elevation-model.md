This is an optional test, that is performed only if required by using the option _--dem_.

Check the elevation of the stations providing the observed values against a digital elevation model (dem). 
If the deviation between the observation elevation and the elevation extracted from the dem is larger than _--dz.dem_ then flag the observation.

_--doit.dem_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.dem 1_); not used AND not tested (_--doit.dem 0_). By default, if _--doit.dem_  is not specified then all the observations will be tested.