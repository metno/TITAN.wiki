This page lists some of the command line arguments. For the complete list use:

`$>./titan.r --help`

Geographical settings
=====================

[Proj4](http://proj4.org/) strings are used to define the coordinate reference systems.

Geographical coordinates in the input file are expected to be latitude and longitude _--proj4from_.
The program converts the geographical coordinates into some sort of ''kilometric'' coordinate reference system (CRS) (_--proj4to_) so to compute distances in metres.

| command-line argument | default | description |
|:---------------------:|:--------|:------------|
| _--proj4from_ | +proj=longlat +datum=WGS84 | geographical coordinates in the input file(s) |
| _--proj4to_ | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | The program converts the geographical coordinates (_--proj4from_) into the specified ''kilometric'' CRS so to compute distances in meters |
| _--proj4laf_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the land-area fraction field |
| _--proj4dem_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the digital elevation model |
| _--proj4t2m_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the two-meter temperature field |
| _--proj4wind_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the wind field |
| _--proj4fg_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the first-guess field (deterministic) |
| _--proj4fge_ (*) | +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06 | proj4 string for the first-guess field (ensemble) |

(*) the proj4 string can be read from the file by using _--...proj4_var_ and _--...proj4_att_ as described [here](https://github.com/metno/TITAN/wiki/Read_netCDF_files).

Note that:
* _t2m.demfile_ is assumed to have the same proj4 string as _t2m_
* _fg.demfile_ is assumed to have the same proj4 string as _fg_
* _fge.demfile_ is assumed to have the same proj4 string as _fge_

Note that:
* The _dem_ is transformed onto the _--proj4to_ CRS
* the _laf_ is transformed onto the _--proj4to_ CRS
* _t2m_ .  If _--proj4t2m_ is equal to _--proj4to_ , then the values at the observation locations are extracted from the field by using a bilinear interpolation. Otherwise, the observation locations (we use _--proj4from_ CRS) are transformed into the _--proj4fg_ CRS before applying the bilinear interpolation. (same for _t2m.demfile_)
* _wind_  .  If _--proj4wind_ is equal to _--proj4to_ , then the values at the observation locations are extracted from the field by using a bilinear interpolation. Otherwise, the observation locations (we use _--proj4from_ CRS) are transformed into the _--proj4fg_ CRS before applying the bilinear interpolation.
* _first-guess_ (det). If _--proj4fg_ is equal to _--proj4to_ , then the values at the observation locations are extracted from the field by using a bilinear interpolation. Otherwise, the observation locations (we use _--proj4from_ CRS) are transformed into the _--proj4fg_ CRS before applying the bilinear interpolation. (same for _fg.demfile_ .
* _first-guess_ (ens). If _--proj4fge_ is equal to _--proj4to_ , then the values at the observation locations are extracted from the field by using a bilinear interpolation. Otherwise, the observation locations (we use _--proj4from_ CRS) are transformed into the _--proj4fg_ CRS before applying the bilinear interpolation. (same for _fge.demfile_ .

Spatial Consistency Test
------------------------
The SCT requires the specification of a region by means of geographical coordinates (_--lonmin_, _--lonmax_, _--latmin_, _--latmin_). 
In fact, the SCT is a composition of several independents SCTs over sub-regions within the specified region.
The sub-regions are created by dividing the region in a grid having a predefined number of rows and columns (_--grid.sct_).
By default, the domain is divided in 20x20 boxes of approximately 77km(x) by 103km(y) each.

![FigO1](https://github.com/metno/TITAN/wiki/figs/domain.png)

--doit arguments
-----------------

--doit..._ command line arguments can be used to specify whether the observations belonging to a particular provider are:
* used and tested __1__
* used and not tested __2__
* not used and not tested __0__

_--doit..._ is specified as a numeric vector, one value for each observation provider.

Available combinations are:

| test         | 0   | 1   | 2   | default |
|:------------:|:---:|:---:|:---:|:-------:|
| --doit.clim  | yes | yes | no  |  1      | 
| --doit.buddy | yes | yes | yes |  1      | 
| --doit.cool  | yes | yes | yes |  1      | 
| --doit.fg    | yes | yes | yes |  1      | 
| --doit.fge   | yes | yes | yes |  1      | 
| --doit.sct   | yes | yes | yes |  1      | 
| --doit.dem   | yes | yes | no  |  1      | 
| --doit.iso   | yes | yes | yes |  1      | 

