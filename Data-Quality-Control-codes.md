* 0 = ok
* 1 = missing metadata
* 2 = plausibility test failed
* 3 = climatological check failed
* 4 = buddy check failed
* 5 = SCT failed
* 6 = observation elevation deviates too much from digital elevation model
* 7 = isolated station

Note that the tests are applied sequentially, if -for example- an observation ends up in having a dqc flag of 7 then the tests 1-6 must have classified the observation as a good one.

Special flags:
* 100 = blacklisted observation
* 200 = keeplisted observation (changed only by missing metadata or plausibility test)
