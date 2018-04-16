## Create and export a .csv file of a GEE Feature Collection  
* Export a feature collection of (latitude, longitude) locations, see the [wiki](https://github.com/Hutchinson-Lab/remote_sensing/wiki/Turning-a-list-of-(latitude,-longitude)-points-into-a-list-of-GEE-Feature-Collections) for creating and exporting a feature collection as a .csv file
* The final feature collection .csv should only have two columns - column 1: sampling event id, column 2: feature location as a point:  
> S7455673, {"geodesic":true,"type":"Point","coordinates":[-121.87207349747572,42.25218816264459]}  
> S7455674, {"geodesic":true,"type":"Point","coordinates":[-123.68780140395853,42.63522934135049]}  
> S7455675, {"geodesic":true,"type":"Point","coordinates":[-119.42317696751269,43.22458391675426]}  
> ...

## Export images 
* Use the appropriate [image_extraction_X.py](https://github.com/Hutchinson-Lab/remote_sensing/tree/master/GEE_scripts) file to download images based on the locations    
