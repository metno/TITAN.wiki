Check if observation is within the range of physically possible values (_--vmin_ and _--vmax_).
The values specified through _--vmin_ and _--vmax_ must be the absolute values of the thresholds. 
The signs of the two thresholds are specified with _--vminsign_ and _--vmaxsign_ , where: 0 indicates a positive value; 1 indicates a negative values. The defaults are 0 for both _--vminsign_ and _--vmaxsign_.

Note that _--tmin_ and _--tmax_ are supported for compatibility with previous versions (before 1.0.0-beta), though their use is deprecated.


**NOTE** the plausibility test is applied to all the observations regardless of their inclusion in the blacklist/keeplist or the _doit_ flags.