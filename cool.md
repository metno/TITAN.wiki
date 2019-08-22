cool stands for Check fOr hOLes in the field.

The cool check has been developed for detecting observations where something strange is happening if compared with the majority of the neighboring observations.
It is particularly useful for precipitation and it is based on the application of a nearest neighbor interpolation to the observed data. 
The interpolation is used to find observations that are responsible for introducing weird patterns, such as e.g. holes, in the analysis.
Note that the observations flagged by the cool check are not necessarily affected by gross measurement errors, rather they are probably too few to properly represent the small-scale process they are observing.

The interpolation is performed over a regular grid covering the spatial domain specified by the user in the general setup of TITAN.
Then, the "cool" grid is defined by specifying the grid resolution.

The algorithm is:
1. The observations are transformed into binary events given a numerical threshold and a condition (e.g., "lt" for "less than").
Then, an observation is a YES where the condition is TRUE or a NO where the condition is FALSE.
1. each gridpoint is assigned YES/NO based on a nearest neighbor interpolation.
The gridded field alternates clumps of connected YES/NO cells.
1. if a clump of connected cells includes less than a predetermined number of observations, then flag those observations as suspicious.

It is possible to define multiple threshold/condition simultaneously.

Parameters
----------

|  name  |   type  | comment |
|--------|---------|---------|
| cool | logical | TRUE if the cool check is required |
| i.cool | numeric | number of iterations (e.g., 2 means that 2 cool checks will be done, one after the other) |
| grid_res.cool | numeric | grid resolution |
| thres.cool | numeric | thresholds used to define binary events |
| condition.cool | character | condition to apply at the threshold (\"lt\"=less than; \"le\"=less or equal than; \"gt\"=greater than; \"ge\"=greater or equal than) |
| n.cool | numeric | minimum number of observations for an "acceptable" clump of connected YES cells. If less than n.cool observations in a clump, then flag all of them as suspicious |
| dh_max.cool | numeric | gridpoints having the nearest observation more than dh_max units apart are set to NAs |