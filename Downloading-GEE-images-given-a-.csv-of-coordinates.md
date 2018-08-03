## Create and export a .csv file of a GEE Feature Collection  
* Export a feature collection of (latitude, longitude) locations, see the [wiki](https://github.com/Hutchinson-Lab/remote_sensing/wiki/Turning-a-list-of-(latitude,-longitude)-points-into-a-list-of-GEE-Feature-Collections) for creating and exporting a feature collection as a .csv file
* The final feature collection .csv should only have two columns - column 1: sampling event id, column 2: feature location as a point:  
> S7455673, {"geodesic":true,"type":"Point","coordinates":[-121.872,42.252]}  
> S7455674, {"geodesic":true,"type":"Point","coordinates":[-123.687,42.635]}  
> S7455675, {"geodesic":true,"type":"Point","coordinates":[-119.423,43.224]}  
> ...

## Export images 
* The feature collection .csv must be named <filename>_0a.csv. If the feature collection .csv exceeds 1000 locations, the file should be split into smaller files each with 1000 locations. The files should then be named according to their offset. All feature collection file(s) should be saved in a directory labeled _points_.
### Ex: 3000 locations (locations.csv)  
--> locations 0-999 (locations_0.csv)  
           locations 1000 - 1999 (locations_1000.csv)  
           locations 2000 - 2999 (locations_2000.csv)  
* Use the appropriate [image_extraction_X.py](https://github.com/Hutchinson-Lab/remote_sensing/tree/master/GEE_scripts) file to download images based on the feature collections    
