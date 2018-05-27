# SMK Admin UI User Guide - Layers Tab
[Back to the Config Editor Page](https://github.com/bcgov/smk/wiki/SMK-Admin-UI-User-Guide%3A-Configuration-Editor)

[Back to ToC](https://github.com/bcgov/smk/wiki/SMK-Admin-UI-User-Guide)

The layers tab is where you'll be able to add and modify layers for your site, as well as add and modify layer queries.

![Layers Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers.jpg)

You can add layers from three different source types

* DataBC's Layer Catalog (ArcGIS Dynamic Layers)
* WMS Service
* Vector layer file (KML, KMZ, GeoJSON, Shapefile)

Layer creation options are found on the left of the Layers tab. Your configurations active layers are found on the right.

## Adding a DataBC Catalog Layer
![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_dbc.jpg)

When you launch the configuration editor, the DataBC Layer Catalog will automatically be queried and the list box populated with available public layers in the layer catalog. Currently the Admin UI configuration editor can only be used with public layers, but it is possible to add any secure layers to your configuration manually (be aware you will need to ensure siteminder login for IDIR credentials when you host your site, or secure layers will not function, even if added manually)

The list view contains an identical folder structure to other catalog tools that utilize MPCM, so the structure and naming should be familiar for users of IMF2 or DMF.

The Layer Catalog contains a large number of layers (increasing daily!), so to assist with locating a desired layer, a search filter function is available above the list.

### How to find and add layers with from the Catalog
First, it's recommended to use a filter. There are a lot of layers and searching manually will be painful. To use the filter, type the name (or a keyword) for the desired layer in the filter text box.

![Filter Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_dbc_filter.jpg)

As you type, a filter will be automatically executed, and your list view will begin to remove any layers/folders that do not contain a matching text string. If you need to clear the filter, click the clear button beside the filter text box.

Once you've located your layer, click once on the check box beside the layer name. Ensure the check box is highlighted.

![Select Layer](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_dbc_select.jpg)

Note that you can select multiple layers at once, or select whole folders if desired (If you do that, be aware it may take a minute to create the config information, so be patient while it loads).

Once you've selected your layers and you're ready to add them to your configuration, click the add arrow to the right of the layer selection list.

![Adding Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_addlayer.jpg)
(It's probably obvious, but the button below will remove a layer from the Active Layers List)

Your layer will be added to your application.

![Active Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_activelayers.jpg)

## Adding a WMS Layer

Content coming soon!

## Adding a Vector Layer
![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_vector.jpg)

SMK supports vector data in GeoJSON format. All vector data you add will be converted into GeoJSON. Currently SMK supports converting the following formats to GeoJSON:

* KML
* KMZ
* Shapefile (in a zip)

SMK only supports data WGS84 in Lat/Long, so ensure your data is always in that format. The translator will not attempt to reproject KML, KMZ, or GeoJSON. Projection is available for Shapefiles in most cases.

### KML / KMZ
KML and KMZ translation uses the latest 2.2 version of the [KML specification](https://developers.google.com/kml/documentation/kmlreference), including [ExtendedData](https://developers.google.com/kml/documentation/kmlreference#extendeddata). Not all ExtendedData formats are handled. SMK only supports simple formatting currently:

```
    <ExtendedData>
        <Data name="someAttribute">
            <displayName>Some Attribute</displayName>
            <value>123 Attribute!</value>
        </Data>
    </ExtendedData>
```

The translation will attempt to create styles for your layer that match styling that exists in the KML, including downloading and attaching any marker symbols included. Note that to support SMKs choice of map viewers, layers are expected to only contain a single data type, so KML/KMZ files with mixed spatial content may not load styling correctly.

### Shapefile
SMK supports importing shapefiles. A shapefile must be submitted in a Zip file, with the shapefile at the root of the zip (no folders). If you do not include a projection file, it will be assumed that your shapefile is in WGS84, and no projection will occur. If you include a db file, the generated GeoJSON will include all attribute data in the json properties.

### Vector Upload Options
![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_vector_opts.jpg)

All vector formats have the same options. Some options are only relevant if you have polygon, line or point data, and can be ignored.

![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_vector_file.jpg)

The first block of options involves the location of your vector file. If you have a GeoJSON file, you can import it, or you can link to it externally. For KML, KMZ and shapefiles, you must upload the file.

### Upload a File
Use the "File" button to select your file. The "Choose Vector Type" dropdown lets you specify the type of file you're uploading. SMK will attempt to use content types to figure out what type of file you submit so it isn't necessary, but using the dropdown ensures your file will be translated by the correct process.

### Embed an external GeoJSON URL
You can embedd an external URL to any GeoJSON file source (but no other vector type). To do so, enter the url where your GeoJSON exists in the URL Location box. This can be any accessible external location, including a rest service endpoint (FME process endpoints work great).

Once you've got a source file in place, you can specify the naming and rendering options.

![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_vector_settings.jpg)

### Name
Enter the name you want for your layer in the "Name" text box. Any string is acceptable, but because this name is used for ID's to linked attachments (source json, markers, etc) special characters are not supported. Alpha-Numeric only.

### Visible
the "Visible" checkbox determines if the layer will be shown when your application is started. If it is checked off, the layer will remain hidden until the user turns it on manually.

### Identifiable
The "Identifiable" checkbox determines if the layer accepts interaction with the identify tool. If this is checked, when you click on a feature the identify tool will attempt to return attribute results. If you don't want to identify the feature (for example, if it doesn't have attributes) leave this unchecked.

### Display as Cluster
The "Display as Cluster" checkbox determines if any available point data will be clustered. For high-density point datasets, we highly recommend that you enable clustering, as it greatly enhances performance. Note that clustering can cause some initial lag during loading as the clusters are calculated. If you have an extremely large volume of points, consider splitting the data, if possible, to speed up loading times.

### Display as Heatmap
The "Display as Heatmap" checkbox determines if any available point data will generate a heatmap layer. Heatmap layers are not interactable, but show a visual representation of feature density.

![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/heatmap_example.jpg)

### Layer Opacity
The "Layer Opacity" textbox accepts decimal values representing the opacity of the whole layer. Acceptable values are 0.0 to 1.0, where 0.0 is totally transparent, and 1.0 is completely visible. Any number higher than 1.0 will be defaulted to 1.0. 

### Stroke Opacity
The "Stroke Opacity" textbox works in the same way as the Layer Opacity box does. This box sets the opacity for linestring and polygon outlines. Stroke Opacity is independent of layer opacity. If your layer opacity is set to 1.0, and the stroke opacity is set to 0.5, linestrings and polygon outlines will display at 0.5 opacity.

### Fill Opacity
The "Fill Opacity" textbox works in the same way as the Stroke Opacity box does. This box sets the opacity for polygon fill colors.

### Stroke Width
The "Stroke Width" textbox accepts decimal values, and determine how thick a linestring or polygon outline will be drawn. The higher the value, the thicker the line. If the stroke is set to 0, no border or linestring will be drawn at all.

### Stroke Style
The "Stroke Style" textbox accepts a comma-seperated string of numbers, representing dash lengths. By default, Stroke Style is set to 1, for a solid line. The Stroke Style follows the [SVG standard](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-dasharray)

### Stroke and Fill Color Pickers
Stroke Color and Fill Color are colour pickers which allow you to select a color for the stroke and fill of a feature. Colours are stored using hex color codes. If you're using a browser that does not accept the HTML5 Color picker input, you can enter a hex code in the text box that will replace it.

Note: If you do not supply a marker image for point data, a buffered polygon will be used to represent your point data. Ensure you supply desired color and opacity values for stroke and fill, even with point datasets.

Finally, if you are supplying a custom marker for point data, you can specify the marker settings:

![DataBC Layers](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_layers_vector_marker.jpg)

### Upload a Marker
To upload a custom marker, click the "Custom Point Marker" button to open the file picker dialog, and select your marker icon. These must be in a PNG format.

### Marker Size and Offset
Once you've selected your marker file, you can specify the size you wish the icon to render with. Enter a whole number (no decimals) into the textboxes provided for "Marker Size X" and "Marker Size Y". the "X" box determines the pixel width the marker will draw at, and the "Y" box determines the height.

Because custom markers may not draw exactly where the real point is, you can use the "Marker Offset X" and "Marker Offset Y" textboxes to supply an offset to the marker image. Typically these are half of the height and width (again, whole numbers only, no decimals) to ensure the middle of the marker is where the feature is. For example, if your size is 10,15, your offsets would likely be 5,7.

## Editing a Layer Options

Content coming soon!

## Working with Queries

Content coming soon!