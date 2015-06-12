2D calculations can be done in QGIS, but I highly recommend a more advanced application to perform volume measurement. There's a "Calc Area"  plugin that can be used to show the values as you edit. This plugin creates a new dialog under the layers dock, which shows the area in m2, ha and another tab with the perimeter distance. In QGIS, you need to start using GRASS to do volume measurement. This requires creating a GRASS environment, importing your raster data into that, setting up a grid and then performing a r.volume calculation. This workflow is so complex that this is something I'd only recommend to expert QGIS users.

Some tools that make volume measurement a lot easier:
* ArcGis
* Global Mapper (very good investment)
* Virtual Surveyor (lots of other functions, performs functions in a 3D environment, so a very visual tool)
* Sputnik (integrates very well with Photoscan). Sputnik can also load your data in KMZ format, which helps to reduce memory usage and reduce load times. This allows you to navigate your data a lot faster and easier.
* 3D tools like Autocad (and Blender)
* Point cloud/mesh tools like CloudCompare and MeshLab

**GlobalMapper workflow**

1. Make sure that your orthomosaic and DEM are in UTM projection, so you get x,y,z values as meters and no scale factors are necessary. If they are not in UTM, you can use QGIS to reproject (warp) raster layers to a suitable coordinate reference system (CRS).

2. Load the reprojected rasters into GlobalMapper. 

3. At this time you may get a light-blue area on screen, which is actually the DEM. You can reconfigure the layers. If you go to layer control, you can tick the layer off, but that also unloads it from the context. What I do is set its transparency to 100%, so you look through the layer. This gives GM full access to the grid data, but you don't clutter up your visual environment.

![Layer control dialog](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/screen_layer_control.jpg)

4. Now you can start measuring. There's a measure tool in the toolbar that can be used for this. You can now draw polygons around hills that you want to measure. At the end right-click to close the area. When you right-click again, you can tell GM what to do. Here you select "measure volume", which opens the following dialog box:

![measurements](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/globalmapper_volume_dialog.jpg)

5. Here you see the power of GM for volume measurements. Calculating "along the line"  means defining an area around the line used to calculate volume, so you can create a path and measure volume on either side. For stock-pile measurements as in the example, you probably want "within feature" and use heights relative to boundary as selected. Obviously, you can change this to do volume calculations relative to some plane.

6. On OK, it calculates the volume and it allows you to specify a name, so you can add this as a feature to a separate vector layer. I did that, so I can add more pile measurements to the same layer. 

7. At the end, you can export the vector layer as a CSV file. You need to tick the "export lines and areas" checkbox.

![export csv](https://github.com/gtoonstra/project-ion/blob/master/wiki-images/screen_export_csv.jpg)

8. The CSV can then be imported into excel by using "export vector". I didn't find a way to remove the units from the numbers for easier post processing, but you can either replace the text with nothing in a text editor or just use the attributes as text values to be included in some GIS diagram. Beyond CSV, there are many more file formats to export to, including PDF and 3D PDF's. 

9. Done!  You now have a list of stockpiles with names. I found that visualization of the data isn't as customizable as in QGIS, so you can return to QGIS to reimport the data you just created (export to SHP file with attributes) and make a pretty report there.

**Sputnik workflow**

Export data to KMZ first (including a "DEM"  KMZ). Import that into sputnik. For the rest, see here:

[https://www.youtube.com/watch?v=z307ReHBuTA](https://www.youtube.com/watch?v=z307ReHBuTA)

**Using 3D tools**

These tools *require* you to export your data to suitable units like UTM. You should be able to export to OBJ from either photoscan or pix4d with a decent vertex density, otherwise your measurements get very coarse. 

Sometimes Z isn't used as up, so you have to rotate the model 90 degrees first over the X or Y axis.

From here, things immediately get hairy. There are multiple approaches:
* Remove things you don't need first to speed up the environment. The exported model is very dense. Keep removing things until you're done.
* Specify each vertex you want to have as part of the model and then "cut"  the model in two and delete the part you don't want.
* Rotate the model until you've aligned the reference plane with the viewing direction, then box select the mesh you want.
* Use scissoring or 'free-hand' tools to make rough cuts of the model, then refine.

Eventually you need to close the mesh. If you want to apply a specific reference plane, then you need to insert that plane and use an intersection. To close up a mesh, you typically have to select all vertices around the outer ring and select the "close mesh" function.

Now you can calculate the volume.

Note that this volume uses the flat-shaded version of the mesh. 

