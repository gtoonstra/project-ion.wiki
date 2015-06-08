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

## Hillshade
The hillshade is a raster that shows the lit and shadowed parts of a piece of terrain by virtually projecting sunlight from a specified aspect. This creates a chart that theoretically makes it easier to interpret the terrain. 

![hillshade image](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/hillshade.jpg)

**Quick Guide**
In QGIS, open your DEM image. Then Select "Raster | Analysis | DEM". Provide your settings for the Azimuth and altitude of the light, set the destination image, then Run the analysis.

**NOTES**
When you have a DEM with lat/long coordinates in degrees and decimals, but elevation in meters, you need to apply 111120 as the scale factor of horizontal vs. vertical. If you exported and projected to UTM, then your horizontal and vertical units are the same, so you don't need to apply the scaling.

**Extensive tutorials**
[http://docs.qgis.org/2.2/en/docs/training_manual/rasters/terrain_analysis.html](http://docs.qgis.org/2.2/en/docs/training_manual/rasters/terrain_analysis.html)

[https://vimeo.com/23458312](https://vimeo.com/23458312)

**Cool visualization ideas**

1. Use the hillshader to visually enrich maps and ortho's. If you ever played with layers in Photoshop, you know that there are ways to have two layers interact by setting the "normal", "screen", "lighten" and "darken" settings. You can do these operations in QGIS too, which you may want to do if any of the layers in use has a different projection and therefore wouldn't come out right in photoshop directly. This is an example of a hillshader applied on a regular orthophoto with a multiply operation selected and 70% transparency applied:
![ortho hillshade multiply](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/ortho_hillshade_multiply.jpg)

***

# From multispectral data (RGB/NIR)
....


***

# From video
.....


***

# From meteorological data
.....
