_doit..._ command line arguments can be used to specify whether the observations belonging to a particular provider are tested.

The available options are:

* _--doit.clim_ can be used to specify whether the observations belonging to a particular provider are tested (_--doit.clim 1_) or not (_--doit.clim 0_). By default, if _--doit.clim_ is not specified then all the observations will be tested.
* _--doit.buddy_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.buddy 1_); used AND not tested (_--doit.buddy 2_); or not used AND not tested (_--doit.buddy 0_). By default, if _--doit.buddy_ is not specified then all the observations will be tested.
* _--doit.sct_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.sct 1_); used AND not tested (_--doit.sct 2_); or not used AND not tested (_--doit.sct 0_). By default, if _--doit.sct_  is not specified then all the observations will be tested.
* _--doit.dem_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.dem 1_); not used AND not tested (_--doit.dem 0_). By default, if _--doit.dem_  is not specified then all the observations will be tested.
* _--doit.iso_ can be used to specify whether the observations belonging to a particular provider are: used AND tested (_--doit.iso 1_); used AND not tested (_--doit.iso 2_); or not used AND not tested (_--doit.iso 0_).
By default, if _--doit.iso_  is not specified then all the observations will be used and tested.
* _--doit.steve_
* _--doit.fg_
* _--doit.fge_