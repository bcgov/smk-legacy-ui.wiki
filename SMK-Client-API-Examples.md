# SMK Client API Examples

## Assumptions 

For the following examples, the reader should assume the following:

- There is a file `index.html` hosted at **https://example.com/demo**. The comment marks where the examples insert the SMK `<script>` element.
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
        "location": {
            "extent": [ -124.0750, 48.3087, -123.2273, 48.7519 ]
        },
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

The examples will provide setup that gives the `<script>` element and the URL that is being requested.
If multiple setups are provided for an example, it is asserted that they all have exactly the same effect.

## Example 1

### Setup 
- `<script>` element
```html
<script src="smk.js"></script>
```

- URL **https://example.com/demo**

### Result

- The map fills browser window.
- The window/tab has title 'SMK Default Map'.
- These tools are available: directions, location, markup, search.
- Map is centered over BC, showing whole province.
- The base map is 'Topographic'.

### Discussion

The `<script>` element doesn't specify a map configuration file, so the default configuration it used.

```
https://
```