Here's a first attempt at the `raster <-> stars` comparison table we talked about in [issue #122](https://github.com/r-spatial/stars/issues/122). This comparison table is currently very rough and many things are for sure imprecise or plain wrong, so take it with a pinch of salt. Any comment or correction is hugely appreciated, please contribute!

Some of the functions (`filter`, `slice`, `mutate`, `select`, `pull`, ...) are provided via `dplyr`, which must be loaded. See `?stars::dplyr`.

## COMMENT LEGEND

? = Not sure / unknown

\* = Not present, low priority

\# = Not present, high priority

NA = Not available by design

## Creating objects
raster | stars | Comment
------------ | ------------- | -------------
{raster, stack, brick} (read) | read_stars or read_stars(along = ...) | 
{stack, brick} (concatenate layers) | c or c(along = ...) |
subset | {[ ] , slice, filter} |
addLayer | c() or c(along = ...) |
dropLayer | {[ ] , slice, filter} |
unstack | combine lapply and {[ ] , slice, filter} |

## Changing spatial extent and/or resolution of objects
raster | stars | Note/comment
------------ | ------------- | -------------
merge | c | #, currently only works for adjacent objects
mosaic | | | ?
crop | filter |
extend | | #
trim | | #
aggregate | | # aggregate.stars, WIP ?
disaggregate | | #
resample | {st_transform, st_warp} |
projectRaster | {st_transform, st_warp} |
shift | | #
flip | | #
rotate | | *
t | | ?

## Cell based computation
raster | stars | Note/comment
------------ | ------------- | -------------
calc | st_apply
overlay | c(along = , ...) %>% st_apply(...)
cover | [ ] <-
mask | [ ] <-
cut | cut
subs |
reclassify | | * forcats::fct_recode ?
init | [ ] <-
stackApply | {[ ] , slice, filter} %>% st_apply
stackSelect |

## Spatial contextual computation
raster | stars | Note/comment
------------ | ------------- | -------------
distance | | #
gridDistance | | *
distanceFromPoints | | #
direction | | *
focal | | *
localFun | | *
boundaries | st_as_sf(as_points=FALSE, merge=TRUE, connect8=TRUE)
clump |
adjacent | | *
area | st_area
terrain | | #
Moran |

## Model predictions
raster | stars | Note/comment
------------ | ------------- | -------------
Predict | | ?
Interpolate | | ?

## Data type conversion
raster | stars | Note/comment
------------ | ------------- | -------------
rasterize | st_as_stars
rasterToPoints | st_as_sf(as_points=TRUE)
rasterToPolygons | st_as_sf(as_points=FALSE, ...)
rasterToContour | | # st_contour, WIP
rasterFromXYZ |
rasterFromCells |

## Summarizing
raster | stars | Note/comment
------------ | ------------- | -------------
cellStats | st_apply
summary | summary(as.vector(. %>% pull))
freq | | *
crosstab |
unique | unique(as.vector(. %>% pull))
zonal | | *

## Accessing values of objects
raster | stars | Note/comment
------------ | ------------- | -------------
getValues | {pull, [[ ]]}
getValuesBlock | {[ ] , slice, filter} %>% pull
getValuesFocal | {[ ] , slice, filter} %>% pull
as.matrix | is present | currently behaves somewhat unexpectedly *
as.array | is present | currently behaves somewhat unexpectedly *
extract (by cell) | {[ ] , slice, filter}
extract (by poligon) | [sf_object]
extract (by point) | aggregate(stars_object, sf_object, function(x) x[1], as_points = FALSE)
sampleRandom | | *
sampleRegular | | *
minValue |
maxValue |
setMinMax |

## Plotting
raster | stars | Note/comment
------------ | ------------- | -------------
plot | plot, geom_stars
plotRGB | | ?
spplot |
image |
persp |
contour |
filledContour |
text |
hist |
barplot |
density |
pairs |
boxplot |

## Getting and setting dimensions
raster | stars | Note/comment
------------ | ------------- | -------------
ncol | st_dimensions(.)$x %>% with(to - from + 1) | I am not sure how to generally get the x dimension name - here it is x
nrow | st_dimensions(.)$y %>% with(to - from + 1) | I am not sure how to generally get the y dimension name - here it is y
ncell | multiply the above
res | st_dimensions | can also not be a constant in case of irregular grids
nlayers | st_dimensions(.)$time %>% with(to - from + 1) | there is no way to generally get the z dimension name - here it is time
names | names
xres | st_dimensions | can also not be a constant in case of irregular grids
yres | st_dimensions | can also not be a constant in case of irregular grids
xmin | st_bbox[1]
xmax | st_bbox[3]
ymin | st_bbox[2]
ymax | st_bbox[4]
extent | st_bbox
origin |
projection | st_crs
isLonLat | st_crs(.) == st_crs(4326)
filename | | NA
bandnr |
nbands |
compareRaster | | *
NAvalue |

## Computing row, column, cell numbers and coordinates
raster | stars | Note/comment
------------ | ------------- | -------------
xFromCol | st_get_dimension_values(., 'x')[col] | I am not sure how to generally get the x dimension name - here it is x
yFromRow | st_get_dimension_values(., 'y')[row] | I am not sure how to generally get the y dimension name - here it is y
xFromCell | | NA
yFromCell | | NA
xyFromCell | | NA
colFromX | | *
rowFromY | | *
rowColFromCell | | NA
cellFromXY | | NA
cellFromRowCol | | NA
cellsFromExtent | | NA
coordinates | st_coordinates
validCell | | NA
validCol | col %>% between(st_dimensions(.)$x$from, st_dimensions(.)$x$to) | I am not sure how to generally get the x dimension name - here it is x
validRow | row %>% between(st_dimensions(.)$y$from, st_dimensions(.)$y$to) | I am not sure how to generally get the y dimension name - here it is y
setValues | [ ] <-
writeRaster | write_stars | currently uses GDAL, somewhat limited
KML |

The format of this table follows the `raster-package` entry in the [raster manual](https://cran.r-project.org/web/packages/raster/raster.pdf).