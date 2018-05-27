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

## Adding a Vector Layer

## Editing a Layer Options

## Working with Queries