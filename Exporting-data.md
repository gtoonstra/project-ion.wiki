## Normal saving

You can save vector layers as a shapefile, but also as a CSV. If you specify "GEOMETRY=AS_XY(Z)" in the layer options and you write as a CSV, it will include the coordinates. This is an interesting thing: coordinates for points are relatively difficult to query in QGIS, you can't right-click anywhere to view them. My personal method is just to zoom in to a point to see the coordinates in the status bar or the method above with export to CSV.

In the process of saving, note that you can reproject the data to other datums and projections.

Raster layers can be saved as well, but the reprojection there isn't guaranteed to work well. If you wish to reproject, I recommend going through "Raster | Projections | Warp (reproject" instead, which will create another raster file in the process.

Obviously, if you save to jpg or png, you probably lose your geo-referenced data, so I always use geotiff to save it as a geo-referenced file. Also, complying with my note about exporting from photogrammetry software, I explicitly include the datum, projection and utm zone in the filename.

## The print composer 

QGIS has a special dialog called a "print composer", which is a very neat way to create compelling maps. The composer allows you to define multiple pages and allocate space on each page for a graph, a part of the map, a specific layer, legends, scales and regular text. 

That doesn't sound like a great deal, but here are a number of photos in two galleries that shows what you can (eventually) do with it: 

[https://www.flickr.com/groups/qgis/pool/](flickr gallery)

[https://www.flickr.com/groups/1478218@N22/](Thematic mapping gallery)

The print composer is a standard component of QGIS.

**Tip #1**
You can export the data to SVG too and then reopen the map files in Inkscape (a popular vector editing tool), which has a lot more features for refinement.

## QGIS3JS
A seriously cool plugin is QGIS3JS. This plugin needs to be installed first through the plugin manager, then you can export DEM layers and your ortho image to a bunch of HTML and JS that can be opened in any WebGL capable browser. This means your viewers do not need to install any specific software to view the result set in 3D.

See: [http://www.geogeoglobal.com/blog/2015/1/13/creating-3d-worlds-using-open-source-gis](http://www.geogeoglobal.com/blog/2015/1/13/creating-3d-worlds-using-open-source-gis)
