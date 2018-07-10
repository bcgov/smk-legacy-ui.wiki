# SMK Client API Examples

## Assumptions 

For the following examples, the reader should assume the following:

- There is a site at **https://example.com/demo**, this will be the base for the URLs used below.

- There is a file `index.html` hosted at URL above.  
The comment marks where the examples insert the SMK `<script>` element.
```html
<!DOCTYPE html>
<html>
    <head>
        <title></title>
        <!-- SMK <script> element -->
        <style>
            #smk-map-frame {
                position: absolute;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;

                margin: 0;
                padding: 0;
            }
        </style>
    </head>

    <body id="smk-map-frame"></body>
</html>
```

- There is a file `map-config.json` in same folder as `index.html`.
```json
{
    "smkId": "test-app",
    "smkRevision": 1,
    "name": "Test App",
    "createdBy": "vivid",
    "published": false,
    "viewer": {
        "type": "leaflet",
        "baseMap": "Streets"
    },
    "tools": [
        { 
            "type": "markup",
            "enabled": false
        },
        { 
            "type": "baseMaps",
            "enabled": true
        }
    ]
}
```

- There is a file `victoria.json` in same folder as `index.html`.
```json
{
    "viewer": {
        "location": {
            "extent": [ -124.0750, 48.3087, -123.2273, 48.7519 ]
        },
    }
}
```

- There is a file `wms-layer.json` in same folder as `index.html`.
```json
{
    "layers": [
        {
            "id": "whse-tantalis-ta-crown-leases-svw",
            "type": "wms",
            "serviceUrl": "https://openmaps.gov.bc.ca/geo/pub/wms",
            "title": "Lease Applications - Tantalis - Colour Filled",
            "layerName": "WHSE_TANTALIS.TA_CROWN_LEASES_SVW",
            "styleName": "Lease-Applications-Tantalis-Colour-Filled",
            "isVisible": true
        }
    ]
}
```

- There is a file `wms-layer-attributes.json` in same folder as `index.html`.
```json
{
    "layers": [
        {
            "id": "whse-tantalis-ta-crown-leases-svw",
            "titleAttribute": "INTRID_SID",
            "geometryAttribute": "SHAPE",
            "attributes": [
                { "id": "intrid-sid", "name": "INTRID_SID", "title": "Intrid Sid" },
                { "id": "disposition-transaction-sid", "name": "DISPOSITION_TRANSACTION_SID", "title": "Disposition Transaction Sid" },
                { "id": "tenure-stage", "name": "TENURE_STAGE", "title": "Tenure Stage" },
                { "id": "tenure-status", "name": "TENURE_STATUS", "title": "Tenure Status" },
                { "id": "tenure-type", "name": "TENURE_TYPE", "title": "Tenure Type" },
                { "id": "tenure-subtype", "name": "TENURE_SUBTYPE", "title": "Tenure Subtype" },
                { "id": "tenure-purpose", "name": "TENURE_PURPOSE", "title": "Tenure Purpose" },
                { "id": "tenure-subpurpose", "name": "TENURE_SUBPURPOSE", "title": "Tenure Subpurpose" },
                { "id": "crown-lands-file", "name": "CROWN_LANDS_FILE", "title": "Crown Lands File" },
                { "id": "tenure-document", "name": "TENURE_DOCUMENT", "title": "Tenure Document" },
                { "id": "tenure-expiry", "name": "TENURE_EXPIRY", "title": "Tenure Expiry" },
                { "id": "tenure-location", "name": "TENURE_LOCATION", "title": "Tenure Location" },
                { "id": "tenure-legal-description", "name": "TENURE_LEGAL_DESCRIPTION", "title": "Tenure Legal  Description" },
                { "id": "tenure-area-derivation", "name": "TENURE_AREA_DERIVATION", "title": "Tenure Area Derivation" },
                { "id": "tenure-area-in-hectares", "name": "TENURE_AREA_IN_HECTARES", "title": "Tenure Area In Hectares" },
                { "id": "responsible-business-unit", "name": "RESPONSIBLE_BUSINESS_UNIT", "title": "Responsible Business  Unit" },
                { "id": "code-chr-stage", "name": "CODE_CHR_STAGE", "title": "Code Chr Stage" }
            ]
        }
    ]
}
```


The examples will provide a setup that gives the `<script>` element and the parameters for URL that is being requested.
The URL parameters (if any) are presented in a list for ease of reading, and the [`URL`]() is linked to the properly formatted URL.
If multiple setups are provided for an example, it is asserted that they all have exactly the same effect.

The setup will have a `<script>` element heading, followed by the URL parameters:

### Setup example

`<script>` element
```html
<script src="smk.js"
    smk-config="show-tool=baseMaps"
></script>
```

[`https://example.com/demo?`](https://example.com/demo?smk-show-tool=baseMaps)
- `smk-show-tool=baseMaps`



## Example 1

Using default configuration.

### Setup 1A
`<script>` element
```html
<script src="smk.js"></script>
```

[`https://example.com/demo?`](https://example.com/demo)

### Result 1

- The map fills browser window.
- The window/tab has title 'SMK Default Map'.
- These tools are available: directions, location, markup, and search.
- Map is centered over BC, showing whole province.
- The base map is 'Topographic'.

### Discussion 1

The `<script>` element doesn't specify a map configuration file, so the default configuration it used.



## Example 2

Loading configuration from a URL.


### Setup 2A
`<script>` element
```html
<script src="smk.js"></script>
```

[`https://example.com/demo?`](https://example.com/demo?smk-show-tool=baseMaps&smk-hide-tool=markup&smk-config={"name":"Test%20App","viewer":{"baseMap":"Streets"}})
- `smk-show-tool=baseMaps`
- `smk-hide-tool=markup`
- `smk-config={"name":"Test App","viewer":{"baseMap":"Streets"}}`


### Setup 2B
`<script>` element
```html
<script src="smk.js"
    smk-config="show-tool=baseMaps|hide-tool=markup|{&quot;name&quot;:&quot;Test App&quot;,&quot;viewer&quot;:{&quot;baseMap&quot;:&quot;Streets&quot;}}"
></script>
```

[`https://example.com/demo?`](https://example.com/demo)


### Setup 2C
`<script>` element
```html
<script src="smk.js"
    smk-config="map-config.json"
></script>
```

[`https://example.com/demo?`](https://example.com/demo)


### Setup 2D
`<script>` element
```html
<script src="smk.js"></script>
```

[`https://example.com/demo?`](https://example.com/demo?smk-config=map-config.json)
- `smk-config=map-config.json`

### Result 2

- The map fills browser window.
- The window/tab has title 'Test App'.
- These tools are available: directions, location, search, and baseMaps.
- Map is centered over BC, showing whole province.
- The base map is 'Streets'.

### Discussion 2



## Example 3

Loading layers.

### Setup 3A
`<script>` element
```html
<script src="smk.js"
    smk-config="map-config.json|wms-layer.json|show-tool=layers"
></script>
```
[`https://example.com/demo?`](https://example.com/demo)


### Setup 3B
`<script>` element
```html
<script src="smk.js"
    smk-config="map-config.json|show-tool=layers"
></script>
```

[`https://example.com/demo?`](https://example.com/demo?smk-config=wms-layer.json)
- `smk-config=wms-layer.json`


### Setup 3C
`<script>` element
```html
<script src="smk.js"
    smk-config="map-config.json"
></script>
```

[`https://example.com/demo?`](https://example.com/demo?show-tool=layers&layer=https%3a%2f%2fopenmaps.gov.bc.ca%2fgeo%2fpub%2fwms,WHSE_TANTALIS.TA_CROWN_LEASES_SVW,Lease-Applications-Tantalis-Colour-Filled,Lease%20Applications%20-%20Tantalis%20-%20Colour%20Filled)
- `smk-config=wms-layer.json`
- `layer=https://openmaps.gov.bc.ca/geo/pub/wms,WHSE_TANTALIS.TA_CROWN_LEASES_SVW,Lease-Applications-Tantalis-Colour-Filled,Lease Applications - Tantalis - Colour Filled`


### Result 3

- The map fills browser window.
- The window/tab has title 'Test App'.
- These tools are available: directions, location, search, markup, and layers.
- Map is centered over BC, showing whole province.
- The base map is 'Streets'.
- The layer list shows one layer: 'Lease Applications - Tantalis - Colour Filled', and it is visible.
- The map shows little green spots for the 'Lease Applications - Tantalis - Colour Filled' layer.

### Discussion 3

