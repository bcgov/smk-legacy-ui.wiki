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

**Not required, default is `"#smk-map-frame"`**

The value of this attribute is a selector that identifies the element that will contain the map.
This selector must match exactly one element, otherwise a fatal error occurs.

#### `smk-title-sel`

**Not required, default is `"head title"`**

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

**Not required, default is `?smk-`**

The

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
