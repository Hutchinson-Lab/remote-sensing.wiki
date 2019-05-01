## Create a Fusion Table of (latitude, longitude) locations
* Start with a .csv of locations where each row is a location with separate latitude and longitude columns
  * [export_randomly_sampled_points.js](https://github.com/Hutchinson-Lab/remote-sensing/blob/master/GEE_scripts/export_randomly_sampled_points.js) creates a random sample of points for a given region
* Use the location .csv create a [fusion table](https://support.google.com/fusiontables/answer/2571232?hl=en&authuser=1)
  * _Note:_ the fusion table must be created under the email address that is associated with your GEE account OR you can share the fusion table with the email address associated with a GEE account
* From the fusion table
  * Select _Change_ from the drop down menu from either column name (latitude or longitude)
  * Select _Location_ for _Type_
  * Check _Two column location_
  * Ensure _Latitude_ and _Longitude_ have the correct column names
  * Select _Save_
  * View locations on a map by selecting _Map of ..._ tab on the main page (points should show up on the map if properly saved)  
## Import Fusion Table into GEE
* Extract docid from Fusion Table URL docid=1Jfbca8XcjExF8Yi-7t4aArcDvrGJQ0f3eG7GwsWO_
* In GEE, create a feature collection variable ` variable points = ee.FeatureCollection('ft:1Jfbca8XcjExF8Yi-7t4aArcDvrGJQ0f3eG7GwsWO');`
## Export Feature Collection as a .csv
*  Using the script [export_feature_collection.js](https://github.com/Hutchinson-Lab/remote-sensing/blob/master/GEE_scripts/export_feature_collection.js) to export the feature collection as a .csv 