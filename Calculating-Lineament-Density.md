# Lineament Density

## Methods

### Inputs

* `Filled_SRTM` (30m DEM) 

### Steps

ArcGIS Pro 3.3.3

1. Using the `Filter` tool, a Low Pass Filter Applied (optional): `LowPass.tif`
2. `Focal Statistics` to create a Mean_Elevation Raster using a `circle` neighborhood with a radius of `100` cells: `FocalLP_C100.tif`
3.  