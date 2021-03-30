It is possible to use as many first-guess or background files as one desires.
The background data needs to be stored as netCDF files.

The command line option is:

``` 
$>titan.r [...] --fg.files fg_file1.ini fg_file2.ini ... fg_fileN.ini [...]
``` 

The option ```--fg.files``` requires the user to specify one configuration file for each background file that needs to be read.

Inside each configuration file, the user is required to specify parameters that enable titan to read the background files.
The user can specify the parameters to read the _main_ file, where the background fields are actually stored, and one _auxiliary_ file, which contains information that will be used to adjust the background files (e.g. the digital elevation model used to adjust the temperature field).

Sometimes, the file names change from run to run (e.g. when there is a date in the file names). 
For convenience, it is possible to specify the name of the files also from the command line through the command line argument `--fg.filenames`.

The list of parameters is:

| parameter | description |
|-----------|-------------|
| main.file | filename of the main file with background data |
| main.varname | variable name |
| main.ndim | number of dimensions of the specified variable |
| main.dimnames | names of the dimensions of the specified variable |
| main.tpos | position of the time dimension |
| main.epos | position of the ensemble dimension |
| main.proj4 | proj4 string of the coordinate reference system |
| main.proj4_var | variable containing the attribute specifying the proj4 |
| main.proj4_att | attribute specifying the proj4 |
| main.t | time to read |
| main.offset | offset. background = offset + background * correction_factor | 
| main.cfact | correction factor (see offset) |
| aux1.file | filename of the auxiliary file |
| aux1.varname | variable name |
| aux1.ndim | number of dimensions of the specified variable |
| aux1.dimnames | names of the dimensions of the specified variable |
| aux1.tpos | position of the time dimension |
| aux1.epos | position of the ensemble dimension |
| aux1.proj4 | proj4 string of the coordinate reference system |
| aux1.proj4_var | variable containing the attribute specifying the proj4 |
| aux1.proj4_att | attribute specifying the proj4 |
| aux1.t | time to read |
| aux1.offset | offset. background = offset + background * correction_factor | 
| aux1.cfact | correction factor (see offset) |


R-Example
==========

```bash
#!/bin/bash
#==============================================================================
export TITANR_PATH=/home/cristianl/projects/titanlab/R/functions
../titan.r --input.files data/privateObs_20180326T08Z.txt data/kdvh_Norway_wmo_2018032608.txt data/kdvh_Norway_nowmo_nomet_2018032608.txt data/kdvh_Norway_nowmo_met_2018032608.txt data/smhi_Sweden_2018032608.txt --output.file ~/data/out.txt --config.files ini/input.ini ini/test_titan.ini ini/buddy.ini --fg.files ini/fg_det.ini ini/fg_ens.ini
```

```R
# test/ini/fg_det.ini
conf <- list(
         # main
         main.offset=-273.15,
         main.file="data/met_analysis_raw_1_0km_nordic_20180326T08Z.nc",
         main.varname="air_temperature_2m",
         main.proj4="+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06",
         main.topdown=T,
         main.ndim=3,
         main.dimnames=c("x","y","time"),
         main.tpos=3,
         # aux1
         aux1.file="data/met_analysis_raw_1_0km_nordic_20180326T08Z.nc",
         aux1.varname="altitude",
         aux1.topdown=T,
         aux1.tpos=NA,
         aux1.ndim=2,
         aux1.dimnames=c("x","y")
         )
```

```R
# test/ini/fg_ens.ini
conf <- list(
         # main
         main.offset=-273.15,
         main.file="data/analysis_raw_ta_20180326T08Z.nc",
         main.varname="air_temperature_2m",
         main.proj4="+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06",
         main.topdown=T,
         main.ndim=4,
         main.dimnames=c("x","y","ensemble_member","time"),
         main.tpos=4,
         main.epos=3,
         # aux1
         aux1.file="data/met_analysis_raw_1_0km_nordic_20180326T08Z.nc",
         aux1.varname="altitude",
         aux1.topdown=T,
         aux1.tpos=NA,
         aux1.ndim=2,
         aux1.dimnames=c("x","y")
         )
```