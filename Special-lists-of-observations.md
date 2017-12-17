Blacklist
---------
List of observations not to include in the tests, presumably because they are wrong.

Blacklist is specified by:
* triplets of (longitude,latitude,IDprovider)
* pairs of (row-number in file,IDprovider)

Observations that meet those criteria are put in the blacklist. The criteria can be specified simultaneously.

Keeplist
--------
List of observations that must be considered as good ones, provided that they have enough metadata and they do not fail the plausibility test.

Keeplist is specified by:
* triplets of (longitude,latitude,IDprovider)
* pairs of (row-number in file,IDprovider)

Observations that meet those criteria are put in the keeplist. The criteria can be specified simultaneously. Keeplist wins over blacklist, if an observation belongs to both lists.

**Note that observations in the keeplist are taken into account in the buddy test and in the SCT, so they can influence the outcomes of these two test. **

