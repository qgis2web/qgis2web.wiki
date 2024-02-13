### "Set all" input
The settings shown on this page can be set massively for all layers using the "Set all" input. The entries dedicated to the checks first insert them all, then remove them, then insert them etc...

![image](https://github.com/qgis2web/qgis2web/assets/89784373/047f212c-63d9-4bc3-98e4-ed94deb1bcac)

### Export

When you launch qgis2web all activated layers in your qgis project will be checked as exportable. If you want to export all the layers of your project, turn them on before launching qgis2web or use the "Set all" input

### Visible

Select whether the layer will be visible on map load. This only determines visibility - the layer will be loaded regardless of this setting:

![Set layer title](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/visible.png?raw=true)

### Popups
Select whether a layer should show a popup and respond or whether the layer should not listen to click events.

OpenLayers popup will show all features information present in a click point, showing layer's name relating to queried feature

![image](https://github.com/qgis2web/qgis2web/assets/89784373/115a0b7f-da73-427d-b042-9fe3995874e4)

Leaflet popup will only show information for one feature at a time

![image](https://github.com/qgis2web/qgis2web/assets/89784373/6c8012b0-cd6a-44c4-ab9e-7bf701aa3430)



### Popup fields

Specify how each field will be labeled in pop-ups
  
| ![no label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/nolabel.png?raw=true) | ![inline label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/inlinelabel.png?raw=true) | ![header label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/headerlabel.png?raw=true) |
|:---------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|
| no label                                                                        | inline label                                                                        | header label                                                                        |

The options will have the following result in the popup:
* `no label` (displays only data in the popup without showing the field name)
* `inline label - always visible` (displays field name on the same line as data)
* `inline label - visible with data` (displays field name on the same line as data, only if data is present)
* `hidden` (keeps information in the popup hidden at all times)
* `header label - always visible` (displays field name above data)
* `header label - visible with data` (displays field name above data, only if data is present)

### Encode to JSON

If unchecked, WFS layers will remain remote WFS layers in the webmap. If checked, the layer will be written to a local GeoJSON file

### Cluster

Cluster point features:

![Cluster point features](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/cluster.png?raw=true)

### GetFeatureInfo

If checked, the wms layers will be queryable with popup

![GetFeatureInfo](https://github.com/qgis2web/qgis2web/assets/89784373/c0c48032-8686-4bd1-8d2c-6ebe85819197)