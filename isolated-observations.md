Isolated observations are flagged as such, the its a user choice whether to consider them useful or not depending on the application.

An observation is defined _isolated_ if it has less than _--n.isol_ neighbors (including the observation itself) within a box of width 2*_--dr.isol_ by 2*_--dr.isol_ centered on the observation location.

_--doit.iso_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.iso 1_); used AND not tested (_--doit.iso 2_); or not used AND not tested (_--doit.iso 0_).
By default, if _--doit.iso_  is not specified then all the observations will be used and tested.