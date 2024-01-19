Give your layers human-friendly names in `Layer properties > General`:

![Set layer title](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitle.png?raw=true)

These will appear in your map's `Layer list`:

![Layer title in layers list](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitleexport.png?raw=true)

Set your layers' scale-dependent visibility, if required:

![Set scale-dependent visibility](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/scaledependent.png?raw=true)

### Alias

Give your layer columns human friendly names via `Layer > Properties > Attributes Form > Select Field > Alias`:

![Field alias](https://github.com/qgis2web/qgis2web/assets/89784373/d973c6e6-5766-442d-b1ea-8c320e959dcd)

### Hidden Fields

Hide the field if you don't want export it, by changing their `Widget Type` to "Hidden". As a result, the information will not appear in the popup.

![Hide Field](https://github.com/qgis2web/qgis2web/assets/89784373/f0d322cb-66f2-4fd8-885a-a15488a4a844)

### Image Photo

If you want to show images in the popup you must set `Widget Type` to "Attachment" and do not change other values. Only the Absolute path is supported.

![Photo](https://github.com/qgis2web/qgis2web/assets/89784373/ab85b263-35da-4d39-a535-26184bba0bf1)

#### Set Absolute Path

![Absolute path](https://github.com/qgis2web/qgis2web/assets/89784373/755f2a31-baf8-4a61-99dd-08da2865841a)

### Layer options

#### Popup fields

Specify how each field will be labeled in pop-ups
  
| ![no label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/nolabel.png?raw=true) | ![inline label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/inlinelabel.png?raw=true) | ![header label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/headerlabel.png?raw=true) |
|:---------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|
| no label                                                                        | inline label                                                                        | header label                                                                        |

#### Popups
Select whether a layer should show a popup and respond or whether the layer should not listen to click events.

#### Visible

Select whether the layer will be visible on map load. This only determines visibility - the layer will be loaded regardless of this setting:

![Set layer title](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/visible.png?raw=true)

#### Encode to JSON

If unchecked, WFS layers will remain remote WFS layers in the webmap. If checked, the layer will be written to a local GeoJSON file

#### Cluster

Cluster point features:

![Cluster point features](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/cluster.png?raw=true)

#### GetFeatureInfo

If checked, the wms layers will be queryable with the popup

![GetFeatureInfo](https://github.com/qgis2web/qgis2web/assets/89784373/c0c48032-8686-4bd1-8d2c-6ebe85819197)
