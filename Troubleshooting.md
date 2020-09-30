## # WORK IN PROGRESS

When something goes wrong with Qgis2web its usually an issue with a certain layer.  You need to isolate each layer and layer settings to find the problem.
1. Load one of your layers into a new blank project.  Make sure to only have single symbol symbology and no labels or anything else. One layer nothing else.  Try and export using Qgis2web.  Repeat for each layer.  If successful for each layer go to step 2.  If you are unsuccessful the next item to check is your data projection. 

there could be something wrong with the projections, attributes and or geometry.

2. Now lets add some symbology to the layer.  Try and export using Qgis2web.  Repeat for each layer.  If successful for each layer go to step 3.

3. Add your labels to the layer.  Try and export using Qgis2web.  Repeat for each layer.  If successful for each layer go to step 4.

4. 
