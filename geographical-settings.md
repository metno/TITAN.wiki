Geographical coordinates in the input file are expected to be latitude and longitude _--proj4from_.
The program converts the geographical coordinates into some sort of ''kilometric'' coordinate reference system (_--proj4to_) so to compute distances in metres.

The SCT requires the specification of a region by means of geographical coordinates (_--lonmin_, _--lonmax_, _--latmin_, _--latmin_). 
In fact, the SCT is a composition of several independents SCTs over sub-regions of the specified region.
The sub-regions are identified by dividing the region in a grid having a predefined number of rows and columns (_--grid.sct_).
By default, the domain is divided in 20x20 boxes of approximately 77km(x) by 103km(y) each.

![FigO1](https://github.com/metno/TITAN/blob/master/figs/domain.png)
