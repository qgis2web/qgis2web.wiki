Give your layers human-friendly names in `Layer properties > General`:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitle.png|alt=Set layer title]]

These will appear in your map's `Layer list`:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitleexport.png|alt=Layer title in layers list]]

Set your layers' scale-dependent visibility, if required:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/scaledependent.png|alt=Set scale-dependent visibility]]

### Layer options

#### Popup fields
Specify how each field will be labelled in popups
  
| ![no label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/nolabel.png) | ![inline label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/inlinelabel.png) | ![header label](https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/headerlabel.png) |
|:---------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|
| no label                                                                        | inline label                                                                        | header label                                                                        |

#### Visible
Select whether the layer will be visible on map load. This only determines visibility - the layer will be loaded regardless of this setting:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/visible.png|alt=Set layer title]]</dd> 

#### Encode to JSON

If unchecked, WFS layers will remain remote WFS layers in the webmap. If checked, the layer will be written to a local GeoJSON file

#### Cluster

Cluster point features:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/cluster.png|alt=Cluster point features]]
