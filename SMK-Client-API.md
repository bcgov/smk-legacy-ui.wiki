# SMK API

SMK is a
## Script element

SMK is designed to require minimal effort to include in your website.
Only one `<script>` element is required, along with one other element (usually a `<div>`) that will contain the map.
The `<script>` element loads the `smk.js` library, which then uses a set of attributes on the `<script>` element to control how SMK will be configured.

### Complete syntax

This is an example `<script>` element with all the attributes that SMK uses.
Each attribute is described in detail below.

    <script src="smk.js"
        smk-container-sel="#smk-map-frame"
        smk-title-sel="#smk-title"
        smk-config="map-config.json|?"
        smk-base-url
        smk-service-url
    ></script>

#### `src`

**REQUIRED**

URL of the `smk.js` library.
The production build of `smk.js` is one big self-contained Javascript file.
Almost all of it's dependencies are inlined into this file.
Howver, the images that SMK uses are **not** inlined, and assumed to located in the `images/` folder relative to the location where `smk.js` is loaded from.
The `smk-base-url` attribute lets you modify this assumption.

The development build loads it's dependencies dynamically at runtime, using the base URL of `smk.js`.

#### `smk-container-sel`

**Not required, default is "`#smk-map-frame`"**

The value of this attribute is a selector that identifies the element that will contain the map.
This selector must match exactly one element, otherwise a fatal error occurs.

#### `smk-title-sel`

**Not required, default is "`head title`"**

The value of this attribute is a selector that identifies the element(s) that will contain the map's title.
This selector may match more than one element, all will get the same text.
The map title is taken from the `name` property in the configuration (see below for more information).

#### `smk-base-url`

**Not required**

The base URL for SMK resources.
This overrides the URL that is derived from the location of `smk.js`.

#### `smk-service-url`

**Not required**

The URL of the smks-api service.
When a SMK app is being tested from the admin UI, this attribute tells SMK how to contact the smks-api service so the locations of attachments can be resolved.

When the SMK app is exported, all the attachments are included in the export package, and contact with the service is unnecessary. This attribute would not normally be used in deployed application.

#### `smk-config`

**Not required, default is "`?smk-`"**

The value of this attribute controls how the map is configured.
It contains a list of directives that specify sources of configuration, in the order to load them.
The sources are loaded left to right, with later sources overlaying earlier sources to produce the final map configuration
The sources are detailed below, and multiple sources are seperated by "`|`".
This implies that "`|`" cannot appear in any of the source definitions; also there is no escaping mechanism.

The default value for this attribute will cause SMK to look at the URL of the host page for any parameters that start with `smk-`. If this behaviour is undesirable, then this attribute should be changed.

##### Configuration sources

Each configuration source definition is one of the following:

- URL

    The URL is assumed to point a file containing JSON map configuration.

- JSON string

    A literal JSON map configuration.

- "*`[OPTION]`*=*`[VALUE]`*"

    Valid values for *`[OPTION]`* and *`[VALUE]`* are defined below.
    This is a shortcut for a useful piece of map configuration.

- "?*`[PREFIX]`*"

    Include this source to cause SMK to parse the parameters of the URL of the host page.
    The URL parameters are parsed in the standard way: first split on occurances of "`&`", and then each parameter is split into a key and value by the first occurance of "`=`".

    For any parameter key that start with *`[PREFIX]`*, the prefix is removed from the key;then the key,value pair is interpreted like "*`[OPTION]`*=*`[VALUE]`*" (as above).

    The *`[PREFIX]`* can be an zero-length string, which means that all parameters of the URL are parsed. The default value for `smk-config` is "`?smk-`", meaning that only URL parameters that start with `smk-` are parsed.

##### Configuration options

The "*`[OPTION]`*=*`[VALUE]`*" configuration source defintion can be one of the following:

- "config=*`[JSON]`* **|** *`[URL]`*"

    Load configuration from a url or from literal JSON.

- "viewer=leafet **|** esri3d"

- "extent=*`[MIN-X]`*,*`[MIN-Y]`*,*`[MAX-X]`*,*`[MAX-Y]`*"
- "center=*`[X]`*,*`[Y]`*,*`[ZOOM]`*"
- "ll=*`[X]`*,*`[Y]`*"
- "z=*`[ZOOM]`*"
- "query=*`[LAYER-ID]`*,*`[CONJUNCTION]`*,**{{** *`[CLAUSE]`* **}}**"
- "query=*`[LAYER-ID]`*,*`[CONJUNCTION]`*,**{{** *`[CLAUSE]`* **}}**"
- "layer=esri-dynamic,*`[URL]`*,*`[MPCM-ID]`* **{** ,*`[TITLE]`* **}**" (currently not functional)
- "layer=wms,*`[URL]`*,*`[LAYER-NAME]`* **{** ,*`[STYLE-NAME]`* **{** ,*`[TITLE]`* **}** **}**"
- "layer=vector,*`[URL]`* **{** ,*`[TITLE]`* **}**"
- "active-tool=*`[TOOL-TYPE]`* **{** ,*`[TOOL-INSTANCE]`* **}**"
- "show-tool=all **|** **{{** *`[TOOL-TYPE]`* **}}**"
- "hide-tool=all **|** **{{** *`[TOOL-TYPE]`* **}}**"
- "show-layer=all **|** **{{** *`[LAYER-ID]`* **}}**"
- "hide-layer=all **|** **{{** *`[LAYER-ID]`* **}}**"

Notation:
- **|** separates alternatives.
- **{ }** encloses parts that are optional.
- **{{ }}** encloses parts that occur one or more times (comma separated).
- *`[JSON]`* is either a URL pointing to JSON configuration file, or literal JSON.
- *`[MIN-X]`*, *`[MAX-X]`*, *`[X]`* is a longitude value.
- *`[MIN-Y]`*, *`[MAX-Y]`*, *`[Y]`* is a latitude value.
- *`[ZOOM]`* is a zoom level from 1 and 30.
- *`[LAYER-ID]`* is the identifier of a layer object.
- *`[CONJUNCTION]`* is either "`and`" or "`or`".
- *`[CLAUSE]`* is "[attribute name] [operator] [value]", where [operator] is either `like`, `=`, `<`, `<=`, `>`, or `>=`.
- *`[URL]`* is a URL.
- *`[MPCM-ID]`* is the identifier of a MPCM layer.
- *`[TITLE]`* is a title
- *`[LAYER-NAME]`* is the WMS name of a layer.
- *`[STYLE-NAME]`* is the WMS name of a style.
- *`[TOOL-TYPE]`* is a SMK tool type name.
- *`[TOOL-INSTANCE]`* is the instance of the SMK tool.

###### Notes
Specify an non-blank value for `smk-config` attribute, like `smk-config="configuration.json"` to prevent the URL arguments from being examined.

Add `"?smk-"` to `smk-config` attribute at position the configuration it should be merged.
Usually this will be after the configuration file url, so `smk-config` attribute might look like: `smk-config="configuration.json|?smk-"`

The configuration settings are merged together strictly from left to right in `smk-config`, and recursively in the URL arguments.

`[X]` is longitude, `[Y]` is latitude. No other coordinate systems are supported.

The `show-tool=all` has maybe surprising behaviour. It **enables** all tools that have already defined by previous configurations. It does not add all tools to the configuration. It is exactly the opposite of `hide-tools=all`, which disables all tools currently configured.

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
