Data Quality Control flags:

| quality code | Description  |
| ------------ |:------------:|
|   0          | ok           |


| Order of application | Quality code (default) | Optional | Fail   | command-line  argument |
| ----------- |:-------:| :-------:|:-----------------------------------------:|-------------:|
| 1           |   11    |    yes   | precipitation and temperature cross-check | --ccrrt.code  |
| 2           |   1     |    no    | missing metadata                          | --nometa.code |
| 3           |   2     |    no    | plausibility test                         | --p.code |
| 4           |   3     |    yes   | climatological check                      | --clim.code|
| 5           |   13    |    yes   | buddy check (event-based)                 | --buddy_eve.code|
| 6           |   4     |    no    | buddy check                               | --buddy.code|
| 7           |   9     |    yes   | STEVE (1st round)                         | --steve.code|
| 8           |   12    |    yes   | puddle check (1st round)                  | --puddle.code|
| 9           |   8     |    yes   | first-guess check (det)                   | --fg.code |
| 10           |   14    |    yes   | 2nd first-guess check (det)                   | --fg2.code |
| 11          |   10    |    yes   | first-guess check (ens)                   | --fge.code|
| 12          |   5     |    no    | SCT                                       | --sct.code|
| 13          |   6     |    yes   | DEM check                                 | --dem.code|
| 14          |   9     |    yes   | STEVE (2nd round)                         | --steve.code|
| 15          |   12    |    yes   | puddle check (2nd round)                  | --puddle.code|
| 16          |   7     |    no    | isolated station                          | --iso.code|

Abbreviations stand for: 
* STEVE, iSolaTed EVent tEst.
* SCT, Spatial Consistency Test.
* _det_ and _ens_ . There are two first-guess checks, one against a deterministic first-guess field and a second against an ensemble of first-guess fields.

The tests are applied sequentially according to the order specified in the table.
For example, if an observation ends up in having a dqc flag of 7 then all the tests applied previously to the ''isolation'' test must have classified the observation as a good one.

NOTE: quality codes can be specified by the user by using the command-line arguments reported in the table.

***

Special flags:
* 100 = blacklisted observation
* 200 = keeplisted observation (changed only by missing metadata or plausibility test)
  * the following tests are allowed to change the flag of an observation in the keeplist:
    * missing metadata
    * plausibility test failed

    keep-listed observations are used -when needed- in all the other tests (SCT, buddy-check,...) but they cannot be flagged as suspect observations, even if they fail the test
