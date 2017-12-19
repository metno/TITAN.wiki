Compare neighbouring observations (i.e. buddies) in a square-box around each observation.

A minimum number of observations (_--n.buddy_) is required in a square-box and the range of elevations in the square-box must not exceed _--dz.buddy_ value.

A loop over several buddy-check -applied sequentially- could be set (_--i.buddy_ specifies the number of iterations).

The buddy check compare the observed value _obs_ against the averaged value in the square-box _avg_ .
The observation is flagged as suspect if the (absolute value of the) difference between _obs_ and _avg_ normalized by the standard deviation in the square-box is greater than a predefined threshold _--thr.buddy_. 

