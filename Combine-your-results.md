## The print composer 

QGIS has a special dialog called a "print composer", which is a very neat way to create compelling maps. The composer allows you to define multiple pages and allocate space on each page for a graph, a part of the map, a specific layer, legends, scales and regular text. 

That doesn't sound like a great deal, but here are a number of photos in two galleries that shows what you can (eventually) do with it: 

[https://www.flickr.com/groups/qgis/pool/](flickr gallery)

[https://www.flickr.com/groups/1478218@N22/](Thematic mapping gallery)

The print composer is a standard component of QGIS.

**Tip #1**
You can export the data to SVG too and then reopen the map files in Inkscape (a popular vector editing tool), which has a lot more features for refinement.

## Clipping DEM and ortho data

Usually the generated orthomosaic has very rough edges with a lot of distortion. To improve the visualization, you can use the "clipper" from qgis to remove those edges. Draw a polygon in a new vector layer to describe the area you want to keep. Make sure to turn off the "editing" button when you finish that vector layer. Now use the "Raster | Extraction | Clipping" function and select the raster to clip and the polygon in the other box. Export this data to a separate TIFF file and use that instead.

