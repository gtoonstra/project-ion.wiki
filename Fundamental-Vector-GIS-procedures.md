Fundamental vector GIS procedures are mostly about drawing on maps. Vector elements are a bunch of relatively simple line, point or polygon elements that convey some information to the information. Sometimes you can derive these from raster data (for example in a contour shapefile), in other cases it's generated from attribute data from a map (number of habitants per some area) and in other cases you draw it yourself (tracing a road on a map). 

You may ask the question:"Why not simply draw over a map in inkscape, isn't that also a vector drawing tool?". Those tools are not georeferenced, so next time you make an orthophoto in the same location and that has a slightly different GSD and/or area, your vector shapes that you took so long to create won't fit and you need to draw everything again. 

![](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/vector-simple.jpg)

## Quick guide in 3 steps

**Create a layer**

Click the "New shapefile layer" function in QGIS. Specify a sensible CRS. Specify if you want to create points, lines or polygons in this layer (no mixing, unfortunately). As soon as you select the feature type, you should also provide "attributes". You can always add more later. Attributes are like extra data for your features: a point may have a name to denote a location, a line may indicate an overhanging cable that is otherwise identified by some serial number, an area may have some associated number of inhabitants or percentage of X. Obviously, multiple attributes are allowed.

You won't usually be entering data manually this way, there are obviously scripts and things you can run to create shapefiles that contain your data which then get plotted on your map, or simply import it from csv files (excel?).

Save the shapefile.

**Add features**

You can now start adding features manually by drawing on the map. In QGIS, you need to click the pencil icon first to start editing. In the same bar, there are additional tools to change the feature paths, move the entire feature, and so forth.

**Stylize the feature**

Define the colors, label the features, apply rule-based styling, there are a host of possibilities here.

**Extended tutorials**

[http://docs.qgis.org/2.8/en/docs/training_manual/create_vector_data/index.html](http://docs.qgis.org/2.8/en/docs/training_manual/create_vector_data/index.html)

**Cool visualization ideas**

1. ...


