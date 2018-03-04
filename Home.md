Data Quality Control of temperature observations.
Several tests are applied sequentially to detect those observations that are most likely affected by: gross measurement errors, large systematic errors and large representativeness errors.
An observation affected by _gross measurement errors_ does not contain any information on the true temperature.
An observation affected by _large systematic errors_ contains information about the real temperature but it cannot be trusted as a correct observation.
An observation is said to have a _large representativeness error_ if it is difficult to recover its value by using the observations in the surroundings. In this last case, the observation is significantly influenced by local atmospheric phenomena taking place at spatial scales that are smaller than the average distance between the observation and the neighbouring ones.



Command line
------------

```
$>./titan.R input_file output_file [options]
```

The detailed description of the input/output is reported [here](https://github.com/metno/TITAN/wiki/Input---Output)