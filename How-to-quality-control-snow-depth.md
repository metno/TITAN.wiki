The following command line performs the quality control of snow-depth data over part of Norway.

`./titan.R test/test_sd_surfex_obs.txt test_sd_surfex_out.txt --fg.file test/test_sd_surfex_fg.nc --config.file test/test_sd_surfex_01.cfg --elev_not_used --dqc_inbox_only --lonmin _12`

The observations to check are provided in the file [test/test_sd_surfex_obs.txt](https://github.com/metno/TITAN/blob/devel/test/test_sd_surfex_obs.txt) and the quality controlled observations will be returned in _test_sd_surfex_out_ .

The configuration file [test/test_sd_surfex_01.cfg](https://github.com/metno/TITAN/blob/devel/test/test_sd_surfex_01.cfg) provides most of the parameters to read the data and perform the tests.

The most interesting test is the check against a first-guess field of snow-depth, which is provided as a gridded field in the netcdf file _test/test_sd_surfex_fg.nc_ .

The flags `--elev_not_used` and `--dqc_inbox_only` allow to customize titan behavior: elevations will be set to zero for all stations, dqc will be made only within a specified box with -12 degrees as the south-west corner (see the TITAN output). 


The TITAN output (version XXXX) is reported in the following:

```
[1] ">> TITAN <<"
[1] "number of observations= 107"
[1] "extension of the domain considered (xmin,xmax,ymin,ymax)= -12 , 28 , 53.25 , 71.8"
[1] "+---------------------------------+"
[1] "test for no metdata, statistics over the whole dataset"
[1] "# observations lacking metadata and/or NAs= 2"
[1] "  # NAs                 = 0"
[1] "  # lon-lat missing (*) = 2"
[1] "  # z missing           = 0"
[1] "  # z out of range      = 0"
[1] "(*) or outside the specified box"
[1] "+---------------------------------+"
[1] "+---------------------------------+"
[1] "Read deterministic first-guess"
[1] "+---------------------------------+"
[1] "test for no metdata (2nd round), statistics over the whole dataset"
[1] "# observations lacking metadata and/or NAs= 2"
[1] "  # NAs                 = 0"
[1] "  # lon-lat missing (*) = 2"
[1] "  # z missing           = 0"
[1] "  # z out of range      = 0"
[1] "(*) or outside the specified box"
[1] "+---------------------------------+"
[1] "plausibility test (2)"
[1] "min/max thresholds = 0 10"
[1] "# <min= 73"
[1] "# >max= 0"
[1] "# suspect observations= 73"
[1] "+---------------------------------+"
[1] "buddy-check (4)"
[1] "priorities -1"
[1] "buddy-check, iteration= 1 /time 0 secs"
[1] "#new suspect observations= 0 (#TOT prid99=0)"
[1] "buddy-check, iteration= 2 /time 0 secs"
[1] "#new suspect observations= 0 (#TOT prid99=0)"
[1] "buddy-check, iteration= 3 /time 0 secs"
[1] "#new suspect observations= 0 (#TOT prid99=0)"
[1] "+---------------------------------+"
[1] "first-guess check det (8)"
[1] "# observations that fail the first-guess check (det)= 1"
[1] "+---------------------------------+"
[1] "SCT (5)"
[1] " stn-by-stn iteration= 1 /#obs checked= 19 /no suspects /time 0.1 secs"
[1] "SCT, iteration= 1 /time 0.1 secs"
[1] "# suspect observations= 0 (prid99=0)"
[1] "+---------------------------------+"
[1] "# isolated observations= 0"
[1] "+---------------------------------+"
[1] "summary:"
[1] " #  NAs, number of observations with no value (NAs)"
[1] " #  sus, number of suspicious observations or no-metadata"
[1] " # good, number of good observations"
[1] " NOTE for sus and good, the statistics consider only observations not NAs"
[1] "summary:"
[1] " #  NAs= 0"
[1] " #  sus= 76 [71%]"
[1] " # good= 31 [29%]"
[1] "+---------------------------------+"
[1] "write the output file"
[1] "test_sd_surfex_out.txt"
[1] "+---------------------------------+"
[1] "normal exit /time 2.3 secs"
```
