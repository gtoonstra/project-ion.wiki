## Orthomosaics and DEM's

Here's a list of tools that are capable of producing orthomosaics and DEM's:

* Agisoft Photoscan (http://http://www.agisoft.com/)
* Pix4D (https://pix4d.com/)
* VisualSfM (http://ccwu.me/vsfm/) + CMPMVS ( http://ptak.felk.cvut.cz/sfmservice/websfm.pl?menu=cmpmvs )
* 123Catch
* ...

_**Tip 1**_
When you export the orthomosaic and the DEM from the photogrammetry software for GIS purposes, try to export them with a UTM projection and annotate the filename with the datum, projection and utm zone. 

The reason is that each raster file maintains x,y,z data about locations. When you use degrees in a WGS84/EPSG4326 projection, then your x,y coordinates for a small indicated area probably small decimals (since they're degrees), but your elevation data is probably in meters. A lot of software cannot deal with reprojecting and converting your numbers on the fly, so it's better to have the data in x,y,z units of equal magnitude. If not, you may get incorrect numbers for volume calculations, slope degrees, areas, distances and so on, or you end up having to apply complicated scaling formulas. 

UTM is such a projection, but it is important to indicate if the data was derived from a WGS84 datum and for completeness, indicate the UTM zone you used for the projection. Example: dem_surveyx_wgs84_utm25s.tif

For more info on UTM, see [here](http://www.dmap.co.uk/utmworld.htm) and [here](http://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system).





## Multispectral data (RGB/NIR)
* Pix4D
...

## Video
* KdenLive
* Sony Las Vegas
* iMovie
* Final Cut Pro

## Meteorological data
...
