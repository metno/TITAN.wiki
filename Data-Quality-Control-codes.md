Data Quality Control flags:

| quality code | Description  |
| ------------ |:------------:|
|   0          | ok           |


| Order of application | Quality code (default) | Optional | Fail   | command-line  argument | latest version |
| ----------- |:-------:| :-------:|:-----------------------------------------:|-------------:|--------------:|
| 1          |   6     |    yes   | DEM check                                 | --dem.code| yes |
| 2           |   11    |    yes   | precipitation and temperature cross-check | --ccrrt.code  | yes |
| 3           |   1     |    no    | missing metadata                          | --nometa.code | yes |
| 4           |   2     |    no    | plausibility test                         | --p.code | yes |
| 5           |   3     |    yes   | climatological check                      | --clim.code| yes |
| 6           |   13    |    yes   | buddy check (event-based)                 | --buddy_eve.code| yes |
| 7           |   4     |    no    | buddy check                               | --buddy.code| yes |
| 8           |   9     |    yes   | STEVE (1st round)                         | --steve.code| no |
| 9           |   12    |    yes   | puddle check (1st round)                  | --puddle.code| no |
| 10           |   8     |    yes   | first-guess check (det)                   | --fg.code | yes | 
| 11          |   10    |    yes   | first-guess check (ens)                   | --fge.code| yes |
| 12          |   5     |    no    | SCT                                       | --sct.code| yes |
| 13          |   9     |    yes   | STEVE (2nd round)                         | --steve.code| no |
| 14          |   12    |    yes   | puddle check (2nd round)                  | --puddle.code| no |
| 15          |   15    |    yes   | cool test              | --cool.code| yes |
| 16          |   7     |    no    | isolated station                          | --iso.code| yes |

Abbreviations stand for: 
* STEVE, iSolaTed EVent tEst.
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
