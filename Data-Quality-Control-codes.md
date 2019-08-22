**Updated to version 2.0.0**

Data Quality Control flags:

| quality code | Description  |
| ------------ |:------------:|
|   0          | ok           |


| # | Code | Optional | Description | command-line argument |
| ----------- |:-------:| :-------:|:-----------------------------------------:|:-------------:|
| 1          |   6     |    yes   | DEM check                                 | --dem |
| 2           |   11    |    yes   | precipitation and temperature cross-check | --ccrrt  |
| 3           |   1     |    no    | missing data or metadata                          | |
| 4           |   2     |    no    | plausibility test                         | |
| 5           |   3     |    yes   | climatological check                      | --month.clim |
| 6           |   13    |    yes   | buddy check (event-based)                 | --buddy_eve |
| 7           |   4     |    no    | buddy check                               | |
| 8           |   8     |    yes   | first-guess check (det)                   | --fg |
| 9          |   10    |    yes   | first-guess check (ens)                   | --fge |
| 10          |   5     |    no    | SCT                                       | |
| 11          |   15    |    yes   | cool test              | --cool |
| 12          |   7     |    no    | isolated station                          | |

Only optional tests require a command-line argument to be triggered.

Abbreviations stand for: 
* cool, Check fOr hOLes in the field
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
