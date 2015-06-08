# From orthomosaic and/or DEM
## Contour lines
Contour lines show the lines where the elevation of the terrain is exactly the same and has uses in many applications for mining, construction, city planning. Contour lines provide quick interpretations on how level a terrain is and an indication of the slope at different levels of elevation, so it helps to estimate volume and steepness. It is one of the simplest 2D mechanisms to do this and is a reasonably effective visualization method.
![Contour Lines](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/50cm-contours.jpg)

**Quick Guide**

In QGIS, load a DEM raster file, then "Raster | Extraction | Contour". Specify your settings and click OK. This generates an ESRI shapefile, which is a vector layer. The vector layer can be rasterized or saved (and reprojected?). 

**Extensive tutorials**

[http://www.qgistutorials.com/en/docs/working_with_terrain.html](http://www.qgistutorials.com/en/docs/working_with_terrain.html)

[http://www.gistutor.com/quantum-gis/20-intermediate-quantum-gis-tutorials/48-quantum-gis-qgis-raster-based-terrain-analysis-techniques.html](http://www.gistutor.com/quantum-gis/20-intermediate-quantum-gis-tutorials/48-quantum-gis-qgis-raster-based-terrain-analysis-techniques.html)

**Cool visualization ideas**

1. Export the contours layers as a KML file for visualization in Google Earth and superimpose them on 30m SRTM data (default elevation data in Google Earth).
2. Use the contour lines and layer this over a map.
3. Add the contour lines and then use "hillshading" effects to deepen the effects of the slopes and ruggedness of the terrain.

## 


***

# From multispectral data (RGB/NIR)
....


***

# From video
.....


***

# From meteorological data
.....
