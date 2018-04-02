Check if observation is within the range of physically possible values (_--vmin_ and _--vmax_).

Note that _--tmin_ and _--tmax_ are supported, though their use is deprecated, for compatibility with version previous that 1.0.0-beta.

**NOTE** the plausibility test is applied to all the observations regardless of their inclusion in the blacklist/keeplist or the _doit_ flags.