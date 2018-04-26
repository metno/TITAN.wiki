_--doit..._ command line arguments can be used to specify whether the observations belonging to a particular provider are:
* used and tested __1__
* used and not tested __2__
* not used and not tested __0__

_--doit..._ is specified as a numeric vector, one value for each observation provider.

Available combinations are:

| test         | 0   | 1   | 2   | default |
|:------------:|:---:|:---:|:---:|:-------:|
| --doit.clim  | yes | yes | no  |  1      | 
| --doit.buddy | yes | yes | yes |  1      | 
| --doit.steve | yes | yes | yes |  1      | 
| --doit.fg    | yes | yes | yes |  1      | 
| --doit.fge   | yes | yes | yes |  1      | 
| --doit.sct   | yes | yes | yes |  1      | 
| --doit.dem   | yes | yes | no  |  1      | 
| --doit.iso   | yes | yes | yes |  1      | 

