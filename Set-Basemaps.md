As of QGIS 3.0 and qgis2web 3.0 basemaps are now handled through the XYZ Tiles data source in QGIS.

### Basemap Sources

Leaflet has a gallery of map providers [HERE](http://leaflet-extras.github.io/leaflet-providers/preview/)

This highlights the URL needed for XYZ Tiles:

![image](https://user-images.githubusercontent.com/10035308/36931604-992ddfe4-1e76-11e8-8f6e-c97842eb548f.png)

You may need to modify the first character from something like:

```
https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png
```
to

```
https://a.tile.openstreetmap.org/{z}/{x}/{y}.png
```

If it requires an API key it will be something like this:

```
https://a.tile.openstreetmap.org/{z}/{x}/{y}.png?apikey=sdf987876sd8vs87s6f8blah
```

### Adding a Basemap using  XYZ Tiles

XYZ Tiles can be accessed from the browser and you can right click on it to add a new connection:

![image](https://user-images.githubusercontent.com/10035308/36931653-ffdc1124-1e77-11e8-9cff-f29f0078232e.png)

Then put in a name for the basemap and the aforementioned URL

![image](https://user-images.githubusercontent.com/10035308/36931688-8568aeb0-1e78-11e8-96c6-28a7e87f6602.png)

You can then drag the newly added basemap from the Browser Menu into the Map. After adding a couple layers, it will look something like this in the preview:

**Openlayers**

![image](https://user-images.githubusercontent.com/10035308/36931802-266d10a6-1e7b-11e8-892b-20f7bf11d199.png)

**Leaflet**

![image](https://user-images.githubusercontent.com/10035308/36931808-46d5acf4-1e7b-11e8-8433-e1a4b4f0d1cd.png)

### Notes
- If you select multiple basemaps, you will only be able to switch between them if you also add a layers list to your map
- Basemaps are normally available on in EPSG:3857
- Openlayers doesn't seem to like layers with api keys, but they seem to work fine with leaflet
- Openlayers will create radio buttons for basemaps, Leaflet creates checkboxes as it treats basemaps the same as the other layers. 