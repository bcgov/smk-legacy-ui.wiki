# SMK Client Configuration

This section presents a complete, annotated SMK map configuration.
The configuration is presented as a [JSON](https://www.json.org/) structure, because that is how it is stored, and passed into the SMK client.

This is the toplevel structure of the JSON object.
Click on a key to get more information.

<pre>
{  
    <a href="#metadata-configuration">"smkId"</a>:       "smk-demo-app",  
    <a href="#metadata-configuration">"smkRevision"</a>: 1,  
    <a href="#metadata-configuration">"createdBy"</a>:   "smk",  
    <a href="#metadata-configuration">"published"</a>:   false,  
    <a href="#metadata-configuration">"name"</a>:        "SMK Demo App",  
    <a href="#metadata-configuration">"project"</a>:     "Demo",  
    <a href="#viewer-configuration"  >"viewer"</a>:      { ... },  
    <a href="#tools-configuration"   >"tools"</a>:       [ ... ],  
    <a href="#layers-configuration"  >"layers"</a>:      [ ... ] 
}
</pre>

## Metadata Configuration

The configuration metadata is the name of the project, who created it, and where it is in it's lifetime.
The values are controlled by the Admin UI, and there is no reason for the application to change them (except possibly `"name"`).

<pre>
{  
    <a href="#smkid-metadata"      >"smkId"</a>:       "smk-demo-app",  
    <a href="#smkrevision-metadata">"smkRevision"</a>: 1,  
    <a href="#createdby-metadata"  >"createdBy"</a>:   "smk",  
    <a href="#published-metadata"  >"published"</a>:   false,  
    <a href="#name-metadata"       >"name"</a>:        "SMK Demo App",  
    <a href="#project-metadata"    >"project"</a>:     "Demo",  
}
</pre>

### `smkId` (Metadata)
`"smkId"`: *String*  *(REQUIRED)*  
The identifer for the Map Configuration.
Derived from the name, and used by the Admin UI.

### `name` (Metadata)
`"name"`: *String*  *(REQUIRED)*  
The name of the SMK configuration. 
This name is used to identify the configuration in the Admin UI, as well as the title for the script attribute [`smk-title-sel`](./SMK-Client-API.md#smk-title-sel-attribute)

### `project` (Metadata)
`"project"`: *String*  *(OPTIONAL)*  
A optional identifier used to group together related map configurations in the Admin UI.

### `smkRevision` (Metadata)
`"smkRevision"`: *Integer*  *(REQUIRED)*  
The current version of the Map Configuration. This will increment when a version is published and a new edit version created.

### `createdBy` (Metadata)
`"createdBy"`: *String*  *(REQUIRED)*  
The name of the user (BCeID or IDIR) that created this Map Configuration.

### `published` (Metadata)
`"published"`: *Boolean*  *(REQUIRED)*  
If `true`, this project is a published version; otherwise this is an editable, in progress version.

## Viewer Configuration
`"viewer"`: *Object*  *(OPTIONAL)*   
The viewer section of configuration controls general aspects of the map viewer itself.

<pre>
{ "viewer": {  
    <a href="#type-viewer"    >"type"</a>:     "leaflet",  
    <a href="#basemap-viewer" >"baseMap"</a>:  "Topographic",  
    <a href="#location-viewer">"location"</a>: {  
        <a href="#locationextent-viewer">"extent"</a>: [ -139.1782, 47.6039, -110.3533, 60.5939 ],  
        <a href="#locationcenter-viewer">"center"</a>: [ -124.76575, 54.0989 ],  
        <a href="#locationzoom-viewer"  >"zoom"</a>:   5,  
    }  
} }
</pre>

### `type` (Viewer)
`"type"`: *String*  *(OPTIONAL)*  
The type of map viewer to use. There are two options:

- `"leaflet"` Use the [Leaflet](https://leafletjs.com/) viewer. (Default) 
- `"esri3d"` Use the [ESRI ArcGIS 3D](https://developers.arcgis.com/javascript/) viewer.

### `baseMap` (Viewer)
`"baseMap"`: *String*  *(OPTIONAL)*  
The name of the default basemap to display.
One of these options:
`"Topographic"` (Default),
`"Streets"`,
`"Imagery"`,
`"Oceans"`,
`"NationalGeographic"`,
`"ShadedRelief"`,
`"DarkGray"`,
or
`"Gray"`.

### `location` (Viewer)
`"location"`: *Object*  *(OPTIONAL)*  
The location that map shows when the map starts.
The default value is the map centered on BC, at zoom level 5, which shows the whole province.

### `location.extent` (Viewer)
`"extent"`: *Array[Number]* *(OPTIONAL)*  
The extent which must be displayed by the map at startup. 
The array contains 4 values, which are in order: *`[MIN-LONG]`*,*`[MIN-LAT]`*,*`[MAX-LONG]`*,*`[MAX-LAT]`*.
This take precedence over any center and zoom settings.

### `location.center` (Viewer)
`"center"`: *Array[Number]* *(OPTIONAL)*  
The center point of the map at startup. 
The array contains 2 values, which are in order: *`[LONG]`*,*`[LAT]`*.

### `location.zoom` (Viewer)
`"zoom"`: *Integer* *(OPTIONAL)*  
The zoom level of the map at startup. 
This is a value from 0 (whole world) to 30.
The default value is 5, which shows the whole province of BC.






## Tools
`"tools"`: *Array[Object]*  *(OPTIONAL)*   
The tools section of configuration controls which tools are available for the user.
The `tools` array contains an object for each tool type being configured.
All tool objects have these configuration properties:

<pre>
{ "tools": [ {
    <a href="#type-any-tool"    >"type"</a>:     "about",
    <a href="#title-any-tool"   >"title"</a>:    "About SMK",
    <a href="#enabled-any-tool" >"enabled"</a>:  true,
    <a href="#icon-any-tool"    >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=help" target="material">"help"</a>,
    <a href="#order-any-tool"   >"order"</a>:    1,
    <a href="#position-any-tool">"position"</a>: "toolbar"
} ] }
</pre>

Many of the tools have additional configuration that can set.
Some of the tools are only available for certain [viewers](#type-viewer).
Enabling a tool that is not available for a particular viewer will have no effect.

These are all the tool types available, click on one to see all the properties (and their default values) for that tool type:

<pre>
{ "tools": [
    { "type": <a href="#about-tool">"about"</a> },
    { "type": <a href="#baseMaps-tool">"baseMaps"</a> },
    { "type": <a href="#coordinate-tool">"coordinate"</a> },
    { "type": <a href="#directions-tool">"directions"</a> },
    { "type": <a href="#dropdown-tool">"dropdown"</a> },
    { "type": <a href="#identify-tool">"identify"</a> },
    { "type": <a href="#layers-tool">"layers"</a> },
    { "type": <a href="#location-tool">"location"</a> },
    { "type": <a href="#markup-tool">"markup"</a> },
    { "type": <a href="#measure-tool">"measure"</a> },
    { "type": <a href="#menu-tool">"menu"</a> }
    { "type": <a href="#minimap-tool">"minimap"</a> },
    { "type": <a href="#pan-tool">"pan"</a> },
    { "type": <a href="#query-tool">"query"</a> },
    { "type": <a href="#scale-tool">"scale"</a> },
    { "type": <a href="#search-tool">"search"</a> },
    { "type": <a href="#select-tool">"select"</a> },
    { "type": <a href="#version-tool">"version"</a> },
    { "type": <a href="#zoom-tool">"zoom"</a> }
] }
</pre>

### `type` (Any Tool)
`"type"`: *String* *(REQUIRED)*  
The type of tool to configure.
One of these options:
[`"about"`](#about-tool),
[`"baseMaps"`](#baseMaps-tool),
[`"coordinate"`](#coordinate-tool),
[`"directions"`](#directions-tool),
[`"dropdown"`](#dropdown-tool),
[`"identify"`](#identify-tool),
[`"layers"`](#layers-tool),
[`"location"`](#location-tool),
[`"markup"`](#markup-tool),
[`"measure"`](#measure-tool),
[`"menu"`](#menu-tool),
[`"minimap"`](#minimap-tool),
[`"pan"`](#pan-tool),
[`"query"`](#query-tool),
[`"scale"`](#scale-tool),
[`"search"`](#search-tool),
[`"select"`](#select-tool),
[`"version"`](#version-tool),
or 
[`"zoom"`](#zoom-tool).

### `title` (Any Tool)
`"title"`: *String* *(OPTIONAL)*  
The title of this tool.
How this property is used depends on the tool type.
Tools that display a button on a toolbar use this property for the button tooltip.
Tools that show a panel use this property for the panel title.
All tools have a default title, but setting this property will override it.

### `enabled` (Any Tool)
`"enabled"`: *Boolean* *(OPTIONAL)*  
If `true` then the tool will be available when the map starts.
If `false`, then the tool will not be available.
Most tools are not enabled by default.

### `icon` (Any Tool)
`"icon"`: *String* *(OPTIONAL)*  
If the tool adds a button to a toolbar, this property gives the name of the icon to display on the button.
The icon set used is the [Material Design Icons](https://material.io/tools/icons/?icon=query_builder&style=baseline).
Each tool has a default value.

### `order` (Any Tool)
`"order"`: *Integer* *(OPTIONAL)*  
If the tool adds a button to a toolbar, this property controls the order in which the tools are added to the toolbar.
The default value is `1`, but some tools have other values as their default.
The tools are added left-to-right in ascending order.

### `position` (Any Tool)
`"position"`: *String* *(OPTIONAL)*  
If the tool adds a button to a toolbar, this property controls which toolbar gets the tool.
The default is `"toolbar"`, but some tools have other default values.
The value of this property is `"toolbar"`; or it can be the name of another tool that can act as a tool container. The tools that can be containers are [`"dropdown"`](#dropdown-tool) or [`"menu"`](#menu-tool).

The tool container must be enabled.

## About Tool

Add a button to the toolbar, that shows a panel with content that taken from the configuration.
It can be used to show any content that the application needs.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"     >"type"</a>:     "about",
    <a href="#title-any-tool"    >"title"</a>:    "About SMK",
    <a href="#enabled-any-tool"  >"enabled"</a>:  false,
    <a href="#icon-any-tool"     >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=help" target="material">"help"</a>,
    <a href="#order-any-tool"    >"order"</a>:    1,
    <a href="#position-any-tool" >"position"</a>: "toolbar",
    <a href="#content-about-tool">"content"</a>:  null
} ] }
</pre>

### `content` (About Tool)
`"content"`: *String* *(OPTIONAL)*  
The content to show in the panel.
This is assumed to be formatted in HTML.
Any styling should be inline in the HTML, or refer to classes that are defined by the enclosing application.

## BaseMaps Tool

Add a button to the toolbar, that shows a panel which lets the user choose which base map they want the map to use.
[This is the list](#basemap-viewer) of base maps to choose from.
If there is a need to restrict the set of base maps the user can choose from, then set the choices property for this tool.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "baseMaps",
    <a href="#title-any-tool"       >"title"</a>:    "Base Maps",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=map" target="material">"map"</a>,
    <a href="#order-any-tool"       >"order"</a>:    3,
    <a href="#position-any-tool"    >"position"</a>: "menu",
    <a href="#choices-baseMaps-tool">"choices"</a>:  null
} ] }
</pre>

### `choices` (BaseMaps Tool)
`"choices"`: *Array[String]* *(OPTIONAL)*  
The list of base maps to let the user choose from.
The names are taken from [this list](#basemap-viewer).

## Coordinate Tool

Adds a coordinate display to the bottom-right corner of the map.
This display shows the current latitude and longitude of the mouse cursor.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "coordinate",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
} ] }
</pre>

## Directions Tool

Add a button to the toolbar, that shows a panel that allows the user to pick locations on the map, and calculate the fastest (or shortest) route between them.

This tool interacts with the [`"identify"`](#identify-tool) and [`"location"`](#location-tool) tools.
When this tool is enabled, the popups for identify and location will contain a button to start a route from that location.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "directions",
    <a href="#title-any-tool"       >"title"</a>:    "Directions",
    <a href="#enabled-any-tool"     >"enabled"</a>:  true,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=directions_car" target="material">"directions_car"</a>,
    <a href="#order-any-tool"       >"order"</a>:    4,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
} ] }
</pre>

## Dropdown Tool

Add a button to the toolbar, that shows a panel that contains other tools.
The tools are presented as a drop-down list at the top of the panel, using the titles of the tools.
When a tool is selected, it's panel is displayed below the drop-down.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "dropdown",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=arrow_drop_down_circle" target="material">"arrow_drop_down_circle"</a>,
    <a href="#order-any-tool"       >"order"</a>:    1,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
} ] }
</pre>

## Identify Tool

Add a button to the toolbar, that *can* show a panel containing a list of features found on the map.
When this tool is enabled, clicking on the map will try to identify all features under the click, within [tolerance](#tolerance-identify-tool) pixels.
The results of this search will be display in the panel, if [showPanel](#showPanel-identify-tool) is true.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"          >"type"</a>:      "identify",
    <a href="#title-any-tool"         >"title"</a>:     "Identify",
    <a href="#enabled-any-tool"       >"enabled"</a>:   false,
    <a href="#icon-any-tool"          >"icon"</a>:      <a href="https://material.io/tools/icons/?icon=info_outline" target="material">"info_outline"</a>,
    <a href="#order-any-tool"         >"order"</a>:     4,
    <a href="#position-any-tool"      >"position"</a>:  "toolbar",
    <a href="#showPanel-identify-tool">"showPanel"</a>: false,
    <a href="#tolerance-identify-tool">"tolerance"</a>: 5
} ] }
</pre>

### `showPanel` (Identify Tool)
`"showPanel"`: *Boolean* *(OPTIONAL)*  
If `true`, then the identify results will be shown in the panel.
If `false`, then the panel won't be shown.
Either way the results are still marked on the map, and clicked on to get a popup with details.

### `tolerance` (Identify Tool)
`"tolerance"`: *Number* *(OPTIONAL)*  
The distance in pixels from the click point that feature must intersect to be found by this tool.

## Layers Tool

Add a button to the toolbar, that shows a panel that lists all the layers configured for the map.
It allows the user to hide or show any layer, and to see the layer legend.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "layers",
    <a href="#title-any-tool"       >"title"</a>:    "Layers",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=layers" target="material">"layers"</a>,
    <a href="#order-any-tool"       >"order"</a>:    3,
    <a href="#position-any-tool"    >"position"</a>: "menu",
} ] }
</pre>

## Location Tool

If this tool is enabled, then clicking on the map will show a popup giving the clicked point's location.
If the [`"identify"`](#identify-tool) or [`"directions"`](#directions-tool) tools are enabled, then buttons are visible on this popup with additional actions.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "location",
    <a href="#title-any-tool"       >"title"</a>:    "Location",
    <a href="#enabled-any-tool"     >"enabled"</a>:  true,
} ] }
</pre>

## Markup Tool

*This tool only works with the [leaflet viewer](#type-viewer).*

Adds markup tools to the map.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "markup",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
} ] }
</pre>

## Measure Tool

Add a button to the toolbar, that shows a panel that allows the user to measure distances or areas on the map.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "measure",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=straighten" target="material">"straighten"</a>,
    <a href="#order-any-tool"       >"order"</a>:    2,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
} ] }
</pre>

## Menu Tool

Add a button to the toolbar, that shows a panel that contains other tools.
The tools are arranged in a toolbar across the top of the panel.
When a tool is selected, it's panel is displayed below the toolbar.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "menu",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=menu" target="material">"menu"</a>,
    <a href="#order-any-tool"       >"order"</a>:    1,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
} ] }
</pre>

## Minimap Tool

*This tool only works with the [leaflet viewer](#type-viewer).*

Adds an overview map in the bottom-right corner of the map.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "minimap",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
} ] }
</pre>

## Pan Tool

If this tool is enabled, then the user is able to change the center location of the map.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "pan",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
} ] }
</pre>

## Query Tool

Add a button to the toolbar, that shows a panel containing an input form.
When user fills out the form and clicks the 'Search' button, a query is performed on a layer, and the results are shown at bottom of the panel, as well as on the map.

The queries are defined on layer objects, this tool needs to know which query to use.
The [instance](#instance-query-tool) property must contain the id of the query object (which is associated with a layer).

This tool is the only one that can appear multiple times in the map configuration, but each one must have a different [instance](#instance-query-tool) value.

The title of the panel and tool button come from the query.
The [icon](#icon-any-tool), [order](#order-any-tool), and [position](#position-any-tool) can be different for each [instance](#instance-query-tool) value.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "query",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=question_answer" target="material">"question_answer"</a>,
    <a href="#order-any-tool"       >"order"</a>:    4,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
    <a href="#instance-query-tool"  >"instance"</a>: null
} ] }
</pre>

### `instance` (Query Tool)
`"instance"`: *String* *(REQUIRED)*  
This must be the id of a query object.

## Scale Tool

Adds a scale display to the bottom-right corner of the map.
This display shows the current scale, and a ruler showing the real ground distance.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:       "scale",
    <a href="#enabled-any-tool"     >"enabled"</a>:    false,
    <a href="#showFactor-scale-tool">"showFactor"</a>: true
    <a href="#showBar-scale-tool"   >"showBar"</a>:    true
} ] }
</pre>

### `showFactor` (Scale Tool)
`"showFactor"`: *Boolean* *(OPTIONAL)*  
If `true`, then the scale display shows the scale factor.

### `showBar` (Scale Tool)
`"showBar"`: *Boolean* *(OPTIONAL)*  
If `true`, then the scale display shows the distance ruler.

## Search Tool

Add a search input field to the toolbar.
The text entered in the input field is used to perform a location search.
The results are marked on the map, and displayed in a panel.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "search",
    <a href="#title-any-tool"       >"title"</a>:    "Search",
    <a href="#enabled-any-tool"     >"enabled"</a>:  true,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=search" target="material">"search"</a>,
    <a href="#order-any-tool"       >"order"</a>:    2,
    <a href="#position-any-tool"    >"position"</a>: "toolbar",
} ] }
</pre>

## Select Tool

Add a button to the toolbar, that shows a panel containing the current selection set.
When this tool is enabled, the [`"identify"`](#identify-tool) tool has an additional action available for features.
The feature can be copied to the selection, so it appears in this panel.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "baseMaps",
    <a href="#title-any-tool"       >"title"</a>:    "Base Maps",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=map" target="material">"map"</a>,
    <a href="#order-any-tool"       >"order"</a>:    3,
    <a href="#position-any-tool"    >"position"</a>: "menu",
    <a href="#choices-baseMaps-tool">"choices"</a>:  null
} ] }
</pre>

## Version Tool

Add a button to the toolbar, that shows a panel containing the version of SMK, and build information.
This is for debugging purposes.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:     "version",
    <a href="#title-any-tool"       >"title"</a>:    "SMK Build Info",
    <a href="#enabled-any-tool"     >"enabled"</a>:  false,
    <a href="#icon-any-tool"        >"icon"</a>:     <a href="https://material.io/tools/icons/?icon=build" target="material">"build"</a>,
    <a href="#order-any-tool"       >"order"</a>:    1,
    <a href="#position-any-tool"    >"position"</a>: "menu"
} ] }
</pre>

## Zoom Tool

If this tool is enabled, then the user is able to change the zoom level of the map.

<pre>
{ "tools": [ {
    <a href="#type-any-tool"        >"type"</a>:        "zoom",
    <a href="#enabled-any-tool"     >"enabled"</a>:     false,
    <a href="#mouseWheel-zoom-tool" >"mouseWheel"</a>:  true,
    <a href="#doubleClick-zoom-tool">"doubleClick"</a>: true,
    <a href="#box-zoom-tool"        >"box"</a>:         true,
    <a href="#control-zoom-tool"    >"control"</a>:     true
} ] }
</pre>

### `mouseWheel` (Zoom Tool)
`"mouseWheel"`: *Boolean* *(OPTIONAL)*  
If `true`, then the map can be zoomed with the mouse wheel.

### `doubleClick` (Zoom Tool)
`"doubleClick"`: *Boolean* *(OPTIONAL)*  
If `true`, then the map will zoom-in on a double-click.

### `box` (Zoom Tool)
`"box"`: *Boolean* *(OPTIONAL)*  
If `true`, then the user can hold the **shift** key and drag a box on the map to zoom in.

### `control` (Zoom Tool)
`"control"`: *Boolean* *(OPTIONAL)*  
If `true`, then there are zoom-in, zoom-out buttons on the map.







## Layers

`"layers"`: *Array[Object]*  *(OPTIONAL)*   
The layers section of the configuration determines the layers that displayed above the base map.
The `layers` array contains an object for each layer that can be shown on the map.
The first layer object in the array is the top-most layer shown on the map, and the first layer in the [`"layers"`](#layers-tool) panel.

All tool objects have these configuration properties:

<pre>
{ "layers": [ {
    <a href="#id-any-layer"           >"id"</a>:            "layer1",
    <a href="#type-any-layer"         >"type"</a>:          "esri-dynamic",
    <a href="#title-any-layer"        >"title"</a>:         "Layer 1",
    <a href="#opacity-any-layer"      >"opacity"</a>:       0.65,
    <a href="#isVisible-any-layer"    >"isVisible"</a>:     true,
    <a href="#isQueryable-any-layer"  >"isQueryable"</a>:   true,
    <a href="#minScale-any-layer"     >"minScale"</a>:      500000,
    <a href="#maxScale-any-layer"     >"maxScale"</a>:      0,
    <a href="#attribution-any-layer"  >"attribution"</a>:   "Copyright 2018",
    <a href="#metadataUrl-any-layer"  >"metadataUrl"</a>:   "http://catalogue/dataset/aca81811-4b08-4382-9af7-204e0b9d2448",
    <a href="#popupTemplate-any-layer">"popupTemplate"</a>: "&lt;div class=\"smk-header\">&lt;h3>**{{ layer.title }}&lt;/h3>&lt;/div>",
    <a href="#attributes-any-layer"   >"attributes"</a>:    [ ... ],
    <a href="#queries-any-layer"      >"queries"</a>:       [ ... ]
} ] }
</pre>

There are the types of layers that can configured:
- [`"esri-dynamic"`](#esri-dynamic-layer)
- [`"wms"`](#wms-layer)
- [`"vector"`](#vector-layer)

### `id` (Any Layer)
`"id"`: *String* *(REQUIRED)*  

### `type` (Any Layer)
`"type"`: *String* *(REQUIRED)*  

### `title` (Any Layer)
`"title"`: *String* *(REQUIRED)*  

### `opacity` (Any Layer)
`"opacity"`: *Number* *(OPTIONAL)*  

### `isVisible` (Any Layer)
`"isVisible"`: *Boolean* *(OPTIONAL)*  

### `isQueryable` (Any Layer)
`"isQueryable"`: *Boolean* *(OPTIONAL)*  

### `minScale` (Any Layer)
`"minScale"`: *Number* *(OPTIONAL)*  

### `maxScale` (Any Layer)
`"maxScale"`: *Number* *(OPTIONAL)*  

### `attribution` (Any Layer)
`"attribution"`: *String* *(OPTIONAL)*  

### `metadataUrl` (Any Layer)
`"metadataUrl"`: *String* *(OPTIONAL)*  

### `popupTemplate` (Any Layer)
`"popupTemplate"`: *String* *(OPTIONAL)*  

### `attributes` (Any Layer)
`"attributes"`: *Array[Object]* *(OPTIONAL)*  

### `queries` (Any Layer)
`"queries"`: *Array[Object]* *(OPTIONAL)*  
