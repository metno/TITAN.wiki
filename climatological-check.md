check if the observation is within the range of climatological values.
The climatological thresholds for the quality control are defined on a monthly basis.

The climatological check is optional, it is performed only if the optional argument _--month.clim_ is passed by the user. The default thresholds _--vmin.clim_ and _--vmax.clim_ are set for Scandinavia.
The signs of the two thresholds are specified with _--vminsign.clim_ and _--vmaxsign.clim_ , where: 0 indicates a positive value; 1 indicates a negative values. The defaults are 0 for both _--vminsign.clim_ and _--vmaxsign.clim_.

Note that _--tmin.clim_ and _--tmax.clim_ are supported for compatibility with previous versions (before 1.0.0-beta), though their use is deprecated.

The observations in the keeplist are not tested.

_--doit.clim_ can be used to specify whether the observations belonging to a particular provider are tested (_--doit.clim 1_) or not (_--doit.clim 0_). By default, if _--doit.clim_ is not specified then all the observations will be tested.
