Give your layers human-friendly names in `Layer properties > General`:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitle.png|alt=Set layer title]]

These will appear in your map's `Layer list`:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitleexport.png|alt=Layer title in layers list]]

Set your layers' scale-dependent visibility, if required:

[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/scaledependent.png|alt=Set scale-dependent visibility]]

### Layer options
<dl>
    <dt>Popup fields</dt>
        <dd>Specify how each field will be labelled in popups
        - no label  
        only the feature attribute value appears in the popup
        - inline label
        - header label</dd> 
    <dt>Visible</dt>
        <dd>Select whether the layer will be visible on map load. This only determines visibility - the layer will be loaded regardless of this setting:
[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/layertitle.png|alt=Set layer title]]</dd> 
    <dt>Encode to JSON</dt>
        <dd>If unchecked, WFS layers will remain remote WFS layers in the webmap. If checked, the layer will be written to a local GeoJSON file</dd>
    <dt>Cluster</dt>
        <dd>Cluster point features:
[[https://github.com/tomchadwin/qgis2web-docs/blob/master/screenshots/cluster.png|alt=Cluster point features]]
</dd>
</dl>