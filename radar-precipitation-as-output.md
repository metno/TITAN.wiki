It is possible to include in the output file the radar-derived precipitation values.
The command line must include the flag _--radarout_ . 
It is possible to specify the provider identifier assigned to the radar data _--radarout.prid_ .
Furthermore, it is possible to aggregate the radar data over a coarser grid _--radarout.aggfact_ .
The aggregation groups rectangular areas to create larger cells and the function used to aggregate the values is the mean [raster:aggregate](https://www.rdocumentation.org/packages/raster/versions/2.6-7/topics/aggregate). Examples of usage are reported [here](https://github.com/metno/TITAN/wiki/precipitation).

There are a few basic assumptions that must be taken into account:
1. the radar data must appear in the command line as the deterministic first-guess field
1. the ensemble of first-guess fields must be specified as it is used for the radar quality check

Note that the radar data undergoes a first quality checked, as described at [first-guess check](https://github.com/metno/TITAN/wiki/fg-det).

The procedure the radar data must follow before being considered reliable enough for the output is:
1. check that the radar-derived precipitation is higher than the first-guess ensemble median. In order to do that, the radar data are aggregated onto the grid of the first-guess ensemble.
1. remove patches of connected cells that are too small (probably clutter)
1. (optional) aggregate radar data onto a coarser grid. _--radarout.aggfact_ must be greater than 1, default is 3.
1. prepare list of valid radar-points onto the coordinate reference system chosen for the output
1. the radar data are written into the output file after the in-situ data, the information reported are: lat, lon, value, prid, dqcflag (set to 0), all the other fields are set to NAs.

