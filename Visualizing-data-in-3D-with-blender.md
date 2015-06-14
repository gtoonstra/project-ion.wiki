There are multiple ways that GIS data can be imported into blender. There exist some plugins that import SHP, some plugins even import georeferenced data, etc. Usually those plugins require quite a bit of work to set up right and get the data right.

## The easiest workflow

From your photogrammetric plugin, export an OBJ and a texture file and import that into blender. Turn on materials, set up your lighting and *ready*. 

This workflow is great to work with the aerial map and the mesh created in your software, but this has two flaws:
* The OBJ file is usually pretty big even for very small areas with immense amount of detail. Reducing the detail of that mesh in a sensible way, one that keeps detail where required and removes detail where it can is pretty complicated.
* You can only use the orthomosaic as a texture due to the way it's mapped. Exchanging this for a different piece of data is pretty hard.

## The second easiest workflow

To get a rough, but correctly rendered model you'd follow this workflow. It's pretty fast:

1. In QGIS, work out what you want to display of the original data. In this example, I just classified the land cover data, generalized the areas quite a bit, then created a new vector layer where I determined how to visualize the classes. The export is done through the composer view, so the amount of data and visualizations you intend to perform can be unlimited in complexity. The composer pretty much exports the view in your viewport, but allows you to set the extents and the resolution (which you can't from "Export as Image"). 

2. Zoom all layers to extent. In this example there's a DEM for elevation, the original ortho and a vector layer with the result:

![Layers prior to export](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/qgis-layers-export-blender.jpg)

3. Open the Map Composer and prepare a "map layout" covering the entire page. You'll come back to this page three times. I rotated the inner map to align the borders to maximize pixel usage. I then resized the map data to fit within the boundaries and exported the "ortho", the "data" and the "DEM" separately. For the DEM, I set the map background in composer to black, so that pixels there fall to the ground and not upwards, covering up the model from the sides. Feel free to manipulate those pixels in some other app elsewhere. You can determine the size of the image by setting the page size or the "dpi" of the image in the sidebar of the map. Do not resize, rework, tweak or work on the map inbetween the exports, or you'll see offsets between the data.

![composer](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/qgis-composer-blender.jpg)

4. Now there are 3 exported jpg's of reasonable sizes and you can start to import that into blender. So fire up blender.

5. Create a new plane of 1x1. Go into "Edit" mode of that plane. Hit "7" to view this plane from above. Then go into edit mode for this plane (<TAB>). Now type "U" and execute "project view (from bounds)". This uv-mapped the plane.

6. In the materials editor, select the image you'd like to use (either the aerial or the "data" image). Now switch blender into material or render view and you should see a boring plane with a texture on it:

![Boring blender texture](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/blender-import-texture.jpg)

7. Now go back into edit mode for the plane. We're going to subdivide the mesh into many quads. In edit mode, hit "W" for subdivide. There's a dialog left below that shows how many subdivisions to perform. Inside the box, type around 300 or so, then tab out. It takes a while for the view to update. 

8. Now go back into model viewing mode (out of edit mode) and add a "displace" modifier to the plane. Create a new texture for this displace modifier. In the textures view, select "image texture" as the source (not clouds), then select the DEM export file. You can tweak with strength and offset settings to define how much exaggeration you want and so on. 

9. Reposition lighting and cameras to produce the final render:

![Blender result](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/qgis-blender-result.jpg)

[Taken from this blog](http://kodex.tumblr.com/post/37038839550/visualising-qgis-data-with-blender), which probably provides some more details.

## Alternatives

There are other ways to import data. Here's a script+wiki that uses QGIS data and a similar method, but keeps original coordinates around, imports actual shapefiles, etc.:

[https://github.com/domlysz/BlenderGIS/wiki/Import-DEM-grid](https://github.com/domlysz/BlenderGIS/wiki/Import-DEM-grid)

There are scripts here and there to perform imports of openstreetmap data:

[https://github.com/vvoovv/blender-geo/wiki/Import-OpenStreetMap-%28.osm%29](https://github.com/vvoovv/blender-geo/wiki/Import-OpenStreetMap-%28.osm%29)

Here's a video showing the use of "osm2world", which converts osm data into OBJ files for a slightly more pleasing result.

[https://www.youtube.com/watch?v=9J5Q1RUGZCU](https://www.youtube.com/watch?v=9J5Q1RUGZCU)
