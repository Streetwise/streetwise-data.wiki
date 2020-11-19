We have implemented a simple density reduction algorithm in our publication of the Gemeindescan-compatible Data Packages. It simply excludes every N'th feature in the geometry. This seems to work adequately in testing, but cannot be expected to provide a homogenous distribution - i.e. areas of the map could be completely cleared instead of reduced with this approach.

![](https://i.imgur.com/KOHCvID.png)

_Screenshot of overlapping original and reduced GeoJSONs in QGIS._

Note that while our team has already implemented several clustering approaches (heatmaps and tiling), we are interested in retaining point-level data and metadata for our use case.

Some alternatives include:

- [Aggregation with dissolve](https://geopandas.org/aggregation_with_dissolve.html) as supported in GeoPandas
- Hexbinning, e.g. using [matplotlib/pyplot](https://matplotlib.org/3.1.1/api/_as_gen/matplotlib.pyplot.hexbin.html)
- Declarative plotting, such as using [MetPy](https://unidata.github.io/MetPy/latest/startingguide.html#station-plots)
- Kernel Density Estimate to do spatial smoothing as in the [geoplot.kdeplot](https://residentmario.github.io/geoplot/plot_references/plot_reference.html#kdeplot) package
- Processing the data externally, e.g. with [GDAL](https://gdal.org/programs/index.html#vector-programs) or [geojson-vt](https://github.com/mapbox/geojson-vt)