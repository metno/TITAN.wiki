First-guess check, ensemble version
===================================
The first-guess checks in-situ observations against an ensemble of gridded fields that is usually the output of a stochastic numerical model.

Read the first guess field from a netCDF file as described [here](https://github.com/metno/TITAN/wiki/first-guess-ens-files).

Extract the first-guess values at station locations by using a bilinear interpolation. Note that temperature is adjusted for elevation differences between the station elevation and the digital elevation model.

In case of precipitation, apply a Box-Cox transformation to the ensemble values and to the in-situ observed values so to reduce the risk of erroneously removing small-scale intense precipitation.

The ensemble members are used to derive the ensemble statistics, which is summarized through: ensemble mean and ensemble standard deviation; ensemble quantiles (first and third quartiles) and inter quartile range.
It is possible to set the minimum values for both the ensemble standard deviation (_--sdmin.fge_) and the ensemble inter quartile range (_--iqrmin.fge_). Values of ensemble standard deviation (or iqr) less than the minimum value will be set to the minimum value.

An observation is flagged as "suspect" if one of the following conditions holds true:

1. First condition:
   ```
   abs(observation - ensemble_mean) > coeff_outliers_sd * infl_fact_sd * ensemble_standard_deviation
   ```
   where: coeff_outliers_sd is the threshold used to identify an outlier (default is 5); infl_fact_sd is the inflaction factor that multiplies the ensemble_standard_deviation, in case of underdispersion of the ensemble.
1. Second condition:
   ```
   (observation - ensemble_quantile(p=0.75) ) > coeff_outliers_iqr * infl_fact_iqr * ensemble_inter_quartile_range
   ```
   where: coeff_outliers_iqr is the threshold used to identify an outlier (default is 5); infl_fact_iqr is the inflaction factor that multiplies the ensemble_inter_quartile_range, in case of underdispersion of the ensemble.
1. Third condition:
   ```
   (ensemble_quantile(p=0.25) - observation ) > coeff_outliers_iqr * infl_fact_iqr * ensemble_inter_quartile_range
   ```
   where: coeff_outliers_iqr is the threshold used to identify an outlier (default is 5); infl_fact_iqr is the inflaction factor that multiplies the ensemble_inter_quartile_range, in case of underdispersion of the ensemble.


Command-line arguments and test parameters
------------------------------------------

| command-line argument | symbol in the Equations |
|:---------------------:|:-----------------------:|
| --csd.fge | coeff_outliers_sd |
| --infsd.fge | infl_fact_sd |
| --ciqr.fge | coeff_outliers_iqr |
| --infiqr.fge | infl_fact_iqr |
