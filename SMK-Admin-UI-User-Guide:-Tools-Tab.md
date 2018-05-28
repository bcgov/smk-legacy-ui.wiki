# SMK Admin UI User Guide - Tools Tab
[Back to the Config Editor Page](https://github.com/bcgov/smk/wiki/SMK-Admin-UI-User-Guide%3A-Configuration-Editor)

[Back to ToC](https://github.com/bcgov/smk/wiki/SMK-Admin-UI-User-Guide)

The Tools tab is where you'll be able to add and modify tools for your site. Tools include all interface and interactable components of your site. The following tools are available for modification:

* Panning
* Zooming
* Directions
* Coordinates
* Scale
* Mini Map
* Attribution
* Measurement
* Markup
* About Panel
* Base Map Selector
* Layer Selector
* Identify Panel
* Feature Selection Panel
* Search Panel

![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools.jpg)

On the left of the Tools Tab, you'll see a list of all of the configurable tools the Admin UI allows you to edit, along will a check box to the left of the title. These check boxes enable or disable a tool. If the box is checked, the tool will be active and available for use by your site. If the box is un-checked, the tool will be disabled and will not be present in your application.

![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_toggle.jpg)

On the right of the Tools Tab, you'll see a series of accordion panels that contain all of the configurable options for a tool. Some tools have no options (you can only enable or disable them) and therefore have no panel. Additionally, if you disable a tool, the accordion panel for that tools options will be hidden.

![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_panels.jpg)

To access a tools configuration, click on the accordion panel header for the tool you wish to modify. It will pop open, and present you will the available options.

## Tool Details
### Panning
When the Panning tool is enabled, it activates the ability for your map to be panned by clicking, holding and dragging the mouse. If the panning tool is disabled, you will not be able to pan your map at all. This is useful when combined with disabling the Zooming tool for a map where you want to keep a static extent active at all times.

The Panning tool has no additional options
### Zooming
When the Zooming tool is enabled, it activates the ability for your map to be zoomed in and out to different scales. If the Zooming tool is disabled, you will not be able to change the zoom level of your map at all. This is useful when combined with disabling the Panning tool for a map where you want to keep a static extent active at all times.

The Zooming tool has the following options:

![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_zoom.jpg)

* Zoom Control Visible on map
  * Determines if the zoom controls will be shown on the map, and not just driven by other controls
* Zoom with Box
  * Enables the ability for the user to hold the "Ctrl" key on their keyboard which clicking, holding, and dragging a box on the map. The map will be zoomed to the drawn extent upon releasing the mouse button
* Zoom in by Double-Click
  * Enables the ability for the user to double-click their mouse button to zoom in
* Zoom with Mouse Wheel
  * Enables the ability for the user to zoom in using the mouse wheel.
### Directions
![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_directions.jpg)
When the Directions Tool is enabled, a route planner will be added to your site. The Directions tool contains no additional configuration.

For instructions on using the Direction tool, please see the [SMK Client Documentation]()
### Coordinates
![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_scale.jpg)
When the Coordinates tool is enabled, the current coordinates (in latitude/longitude) where your mouse pointer is located will be displayed on the map, at the bottom right.

The Coordinates tool has no additional configuration.
### Scale
When the Scale tool is enabled, the current map scale will be displayed on the map at the bottom right.

The Scale tool has the following options:
![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_scale_opt.jpg)
* Show a scale bar on map
  * Displays a scale bar on the map
* Show the scale factor on map
  * Displays the current extents scale factor
### Mini Map
When the Mini Map tool is enabled, a key map will be displayed on the bottom right corner of the map.

The Mini Map tool has the following options:
![Tools Tab](https://github.com/dhlevi/smk/blob/master/smk-parent/smk-ui/docs/smk_admin_editor_tools_minimap.jpg)

You have the option to choose which base map style will be used by the mini map. Select one of the radio buttons to set the base map style.
### Attribution
When the Attribution tool is enabled, any admin defined layer attribution will be added to the attribution bar at the bottom of the map.

The Attribution tool has no additional configuration.
### Measurement
When the Measurement tool is enabled, measurement utilities will be added to the map.

The Measurement tool has no additional configuration.
### Markup
When the Markup tool is enabled, custom markup and drawing utilities will be added to the map.

The Markup tool has no additional configuration.
### About Panel
### Base Map Selector
### Layer Selector
### Identify Panel
### Feature Selection Panel
### Search Panel