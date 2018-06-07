The buddy check is active when the flag _--buddy_eve_ is specified on the command line.

Compare the occurrence of an event at a station location (or centroid observation) against its neighbours (i.e. buddies) in a predefined square-box (_--dr.buddy_).

By definition, the event A is occurring at a station point if the observed value is less than a specified threshold (_--thr_eve.buddy_eve_). The rules that define suspect observations are (T = _--thr.buddy_eve_ ):

| obs centroid | T < 1 | T >= 1 |
|--------------|-------|--------|
| A "yes" | P(A "yes" \| buddies) < (T*100)% | A "yes" in less than T buddies |
| A "no"  | P(A "no" \| buddies ) < (T*100)% | A "no" in less than T buddies |

where P(A "xxx" | buddies ) = number of buddies where event is "xxx" / number of buddies.

A minimum number of observations (_--n.buddy_eve_) in the square-box is required and the range of their elevations must not exceed _--dz.buddy_ metres.

Several thresholds can be specified, each of them defining an event.
Different events are treated independently from each other.
The threshold-dependent quantities are: _--dr.buddy_eve_ , _--thr.buddy_eve_ , _--n.buddy_eve_ and _--dz.buddy_eve_.

A loop over several buddy-check -applied sequentially- could be set (_--i.buddy_eve_ specifies the number of iterations).

It is possible to assign priorities to the different providers (_--prio.buddy_eve_). One positive value for each provider. The lower the number the more priority that provider gets. In the first round of the buddy check, high priority observations are not compared against lower priority observations. From the second round onwards, priorities are ignored.

In the case of temperature, elevation differences are taken into account because all observations are reported to the elevation of the centroid observation before averaging (by assuming a linear vertical profile of temperature with a lapse rate of -0.0065 degC/m as defined in the ICAO international standard atmosphere).