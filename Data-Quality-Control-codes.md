Data Quality Control flags:

| quality code | Description  |
| ------------ |:------------:|
|   0          | ok           |


| Order of application | Quality code | Optional | Fail                    |
| -------------------- |:------------:| :-------:|------------------------:|
| 1                    |   1          |    no    | missing metadata        |
| 2                    |   2          |    no    | plausibility test       |
| 3                    |   3          |    yes   | climatological check    |
| 4                    |   4          |    no    | buddy check             |
| 5                    |   9          |    yes   | STEVE (1st round)       |
| 6                    |   8          |    yes   | first-guess check (det) |
| 7                    |   10         |    yes   | first-guess check (ens) |
| 8                    |   5          |    no    | SCT                     |
| 9                    |   6          |    yes   | DEM check               |
| 10                   |   9          |    yes   | STEVE (2nd round)       |
| 11                   |   7          |    no    | isolated station        |

The tests are applied sequentially according to the order specified in the table.
For example, if an observation ends up in having a dqc flag of 7 then all the tests applied previously to the ''isolation'' test must have classified the observation as a good one.

SCT stands for Spatial Consistency Test.
STEVE stands for iSolaTed EVent tEst.
There are two first-guess checks, one against a deterministic first-guess field and a second against an ensemble of first-guess fields.

A failure of the DEM check means that the observation elevation deviates too much from the digital elevation model.

STEVE and the fist-guess check have a code that is greater than the others because they have been added after the first TITAN version.

NOTE: the quality codes can be defined by the user by using the options: _--nometa.code_ , _--p.code_ , _--clim.code_ , _--buddy.code_ , _--sct.code_ , _--dem.code_ , _--isol.code_ , _--fg.code_ , _--steve.code_ , _--black.code_ , _--keep.code_ .

***

Special flags:
* 100 = blacklisted observation
* 200 = keeplisted observation (changed only by missing metadata or plausibility test)
  * the following tests are allowed to change the flag of an observation in the keeplist:
    * missing metadata
    * plausibility test failed

    keep-listed observations are used -when needed- in all the other tests (SCT, buddy-check,...) but they cannot be flagged as suspect observations, even if they fail the test
