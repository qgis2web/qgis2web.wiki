Give your layers human-friendly names in `Layer properties > Source`

Single quotes `'` and quotation marks `"` are supported but try not to use them

![image](https://github.com/qgis2web/qgis2web/assets/89784373/2d3d2a67-ce26-4f9e-a6d6-1098226187d0)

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

Set the absolute path as the field text:

![Absolute path](https://github.com/qgis2web/qgis2web/assets/89784373/755f2a31-baf8-4a61-99dd-08da2865841a)

The result in your map will look like this:

![image](https://github.com/qgis2web/qgis2web/assets/89784373/44e07068-9b3e-4da8-a0da-a773a990f474)
