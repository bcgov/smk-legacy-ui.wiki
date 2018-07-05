# SMK Client Configuration

This section presents a complete, annotated SMK map configuration.
The configuration is presented as a [JSON](https://www.json.org/) structure, because that is how it is stored, and passed into the SMK client.

This is the toplevel structure of the JSON object.
Click on a key to get more information.

`{`  
&nbsp;&nbsp;&nbsp;[`"smkId"`](#metadata-configuration)`: "test-app",`  
&nbsp;&nbsp;&nbsp;[`"smkRevision"`](#metadata-configuration)`: 1,`  
&nbsp;&nbsp;&nbsp;[`"createdBy"`](#metadata-configuration)`: "bwj",`  
&nbsp;&nbsp;&nbsp;[`"published"`](#metadata-configuration)`: false,`  
&nbsp;&nbsp;&nbsp;[`"name"`](#metadata-configuration)`: "SMK Demo App",`  
&nbsp;&nbsp;&nbsp;[`"project"`](#metadata-configuration)`: "Demo",`  
&nbsp;&nbsp;&nbsp;[`"viewer"`](#viewer-configuration)`: { ... },`  
&nbsp;&nbsp;&nbsp;[`"tools"`](#tools-configuration)`: [ ... ],`  
&nbsp;&nbsp;&nbsp;[`"layers"`](#layers-configuration)`: [ ... ],`  
`}`

## Metadata Configuration

The configuration metadata is the name of the project, who created it, and where it is in it's lifetime.
The values are controlled by the Admin UI, and there is no reason for the application to change them (except possibly `"name"`).

`{`  
&nbsp;&nbsp;&nbsp;[`"smkId"`](#smkid-metadata)`: "test-app",`  
&nbsp;&nbsp;&nbsp;[`"smkRevision"`](#smkrevision-metadata)`: 1,`  
&nbsp;&nbsp;&nbsp;[`"createdBy"`](#createdby-metadata)`: "bwj",`  
&nbsp;&nbsp;&nbsp;[`"published"`](#published-metadata)`: false,`  
&nbsp;&nbsp;&nbsp;[`"name"`](#name-metadata)`: "SMK Demo App",`  
&nbsp;&nbsp;&nbsp;[`"project"`](#project-metadata)`: "Demo"`  
`}`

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

`{ "viewer": {`  
&nbsp;&nbsp;&nbsp;[`"type"`](#type-viewer)`: "leaflet",`  
&nbsp;&nbsp;&nbsp;[`"baseMap"`](#basemap-viewer)`: "Topographic",`  
&nbsp;&nbsp;&nbsp;[`"location"`](#location-viewer)`: {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`"extent"`](#location-extent-viewer)`: [ -139.1782, 47.6039, -110.3533, 60.5939 ],`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`"center"`](#location-center-viewer)`: [ -124.76575, 54.0989 ],`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`"zoom"`](#location-zoom-viewer)`: 5,`  
&nbsp;&nbsp;&nbsp;`}`  
`} }`

### `type` (Viewer)
`"type"`: *String*  *(OPTIONAL)*  
The type of map viewer to use. There are two options:

- `"leaflet"` Use the [Leaflet](https://leafletjs.com/) viewer. (Default) 
- `"esri3d"` Use the [ESRI ArcGIS 3D](https://developers.arcgis.com/javascript/) viewer.

### `baseMap` (Viewer)
`"baseMap"`: *String*  *(OPTIONAL)*  
The name of the default basemap to display.
One of these options:

- `"Topographic"` (Default)
- `"Streets"`
- `"Imagery"`
- `"Oceans"`
- `"NationalGeographic"`
- `"ShadedRelief"`
- `"DarkGray"`
- `"Gray"`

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

The tools section of configuration controls which tools are available for the user.
Many of the tools have additional configuration that can set.



## Layers

The viewer section of configuration controls general aspects of the map viewer itself.

    "tools": [
        { "type": "measure" },
        { "type": "scale",
            "showFactor": true,
            "showBar": true },
        { "type": "coordinate" },
        { "type": "minimap", "baseMap": "Imagery" },
        { "type": "markup", "enabled": false },
        { "type": "measure", "enabled": false },
        { "type": "directions" },
        { "type": "pan" },
        { "type": "zoom",
            "mouseWheel": true,
            "doubleClick": true,
            "box": true,
            "control": true
        },
        { "type": "about",
            "content": "This application is a demonstration of Simple Mapping Kit (SMK).<p>It is a standalone web app."
        },
        { "type": "baseMaps" },
        { "type": "layers", "position": "toolbar" },
        { "type": "search" },
        { "type": "identify" },
        { "type": "select" },
        { "type": "menu", "enabled": true }
    ]

### Attributes

### Options

## Configuration model
## Metadata
## Viewer
## Tools
### About
### BaseMaps
### Coordinate
### Directions
### Dropdown
### Identify
### Layers
### Location
### Markup
### Measure
### Menu
### Minimap
### Pan
### Query
### Scale
### Search
### Select
### Version
### Zoom
## Layers
### WMS
### Esri Dynamic
### Vector
