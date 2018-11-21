Description
-----------

This test detects and flags isolated observations either above or below specified thresholds.
The test has been designed for precipitation, so to check e.g., for isolated wet or dry observations.

STEVE is based on Delaunay triangulation (''tri.mesh'' function, R-package tripack).
Given (i) the observations, (ii) a threshold _thres_ (e.g., 0.1 mm) and (iii) a condition (e.g., ''less than''), an event _Eve_ is defined (e.g., ''the observation is less than 0.1 mm'').
The continuous observations are transformed into binary observations depending on the event that is TRUE for the observation. 
The observational network is naturally divided into two subsets (i) the _EveT_ (Event TRUE) observations (ii) the _EveF_ (Event FALSE) observations.
STEVE checks the _EveT_ observations only aiming at detecting those _EveT_ observations that are surrounded by a majority of _EveF_ observations.

We describe the application of STEVE to an arbitrary _EveT_ observation/station (indicated in the following as the ''reference'' observation or station), then STEVE is applied in the same way to all the observations.
A subset _S_ of observations is selected, such that _S_ contains only the neighboring observations (up to a maximum of _pmax_ stations) that are located within a distance of _Dmax_ from the reference observation.
_S_ can contain both _EveF_ or _EveT_ observations.
The Delaunay triangulation procedure is applied to _S_ such that the stations/observations are represented as nodes in the triangulation.
The next step is to identify those nodes that are directly in contact with the node of the reference station or that are in contact with it by just one intermediate node.
These subsets of nearest nodes is used to define the subset _U_ (of _S_ ) that contains only the observations that STEVE is going to use for checking the reference observation.
In particular, the reference observation is flagged as failing the STEVE test if the following three conditions are simultaneously valid:
* the number of _EveT_ observations in _U_ is less than a user-defined threshold _n_
* the fraction of _EveT_ observations in _U_ is less than a user-defined threshold _frac_
* the nearest _EveT_ observations in _U_ is far enough (distant more than the user-defined threshold _dmin_next_ )

STEVE as it is implemented in TITAN allows to user for the specification of an arbitrary number of thresholds _thres_ . However, given a threshold, two conditions are predefined: ''less than'' and ''greater or equal to'' _thres_ .
Then, STEVE detects isolated stations/observations (in the sense previously defined) for the two events:
* _EveLT_ the observation is less than _thres_ , with STEVE-parameter names including the string ''lt'' ( _n_lt_ , _frac_lt_ , ... )
* _EveGE_ the observation is greater or equal to _thres_ , with STEVE-parameter names including the string ''ge'' ( _n_ge_ , _frac_ge_ , ... )

Parameters
----------

|  name  |   type  | comment |
|--------|---------|---------|
| steve | logical | TRUE if the STEVE is requested by the user |
| i.steve | numeric | number of STEVE iterations |
| thres.steve | numeric, array | threshold defining events (see _thres_ in the Description) |
| pmax_lt.steve | numeric, array | _EveLT_ case, maximum number of stations (see _pmax_ in the Description). The vector has the same dimension of ''thres.steve''. |
| dmax_lt.steve | numeric, array | _EveLT_ case, maximum distance (see _Dmax_ in the Description). The vector has the same dimension of ''thres.steve''. |
| n_lt.steve | numeric, array | _EveLT_ case, threshold for the number of _EveT_ neighboring stations (see _n_ in the Description). The vector has the same dimension of ''thres.steve''. |
| frac_lt.steve | numeric, array | _EveLT_ case, threshold for the percentage of _EveT_ neighboring stations (see _frac_ in the Description). The vector has the same dimension of ''thres.steve''. |
| dmin_next_lt.steve | numeric, array | _EveLT_ case, threshold defining the minimum distance to the nearest _EveT_ observations for an observation to be considered as isolated (see _dmin_next_ in the Description). The vector has the same dimension of ''thres.steve''. |
| pmax_ge.steve | numeric, array | _EveGE_ case, maximum number of stations (see _pmax_ in the Description). The vector has the same dimension of ''thres.steve''. |
| dmax_ge.steve | numeric, array | _EveGE_ case, maximum distance (see _Dmax_ in the Description). The vector has the same dimension of ''thres.steve''. |
| n_ge.steve | numeric, array | _EveGE_ case, threshold for the number of _EveT_ neighboring stations (see _n_ in the Description). The vector has the same dimension of ''thres.steve''. |
| frac_ge.steve | numeric, array | _EveGE_ case, threshold for the percentage of _EveT_ neighboring stations (see _frac_ in the Description). The vector has the same dimension of ''thres.steve''. |
| dmin_next_ge.steve | numeric, array | _EveGE_ case, threshold defining the minimum distance to the nearest _EveT_ observations for an observation to be considered as isolated (see _dmin_next_ in the Description). The vector has the same dimension of ''thres.steve''. |


Example: isolated dry observations
-----------------------------------
Example. Run the test:

`./titan.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 -iB 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 9 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc
`

The Figure shows a subregion on the Norwegian west-coast, the symbols mark observation points: the blue circles are observations measuring precipitation (''wet''); the gold squares are observations not measuring precipitation (''dry'') and the red triangles are dry observations that have been flagged as suspect by the test.

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_dry_343.png)


Example: isolated wet observations
-----------------------------------

Example. Run the test:

`./titan.R test/privateObs_2017011104.txt test/dqc.txt -c -v -fF test/klinogrid_RR1_utm33_sN21Km_radar_MEPS_2017011104.nc --month.clim 1 -iS 3 -iB 3 --debug --debug.dir /home/cristianl/scratch --DhorMin.sct 500 --thr.sct 9 --dem --dem.file /home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc`

The Figure shows a subregion on the Norwegian west-coast, the symbols mark observation points: the blue circles are observations measuring precipitation (''wet''); the gold squares are observations not measuring precipitation (''dry'') and the cyan triangles are wet observations that have been flagged as suspect by the test.

![FigO1](https://github.com/metno/TITAN/wiki/figs/poseidon_wet_1754.png)