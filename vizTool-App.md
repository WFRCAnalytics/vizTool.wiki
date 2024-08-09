# `VizMap.js`

## Overview
The `vizmap.js` script is designed to manage and visualize geographic data using the Esri ArcGIS API. It provides functionalities for loading GeoJSON layers, applying visual styles, rendering maps, and interacting with various data layers in a web-based map application. The `VizMap` class serves as the core of this script, handling the data processing, map rendering, and UI interactions.

## Table of Contents
- [Dependencies](#dependencies)
- [Class: VizMap](#class-vizmap)
  - [Constructor](#constructor)
  - [Methods](#methods)
    - [afterUpdateSidebar()](#afterupdatesidebar)
    - [afterUpdateAggregator()](#afterupdateaggregator)
    - [generateIdFromText(text)](#generateidfromtexttext)
    - [renderSidebar()](#rendersidebar)
    - [getScenarioMain()](#getscenariomain)
    - [getScenarioComp()](#getscenariocomp)
    - [getDataMain()](#getdatamain)
    - [getDataWeightMain()](#getdataweightmain)
    - [getDataComp()](#getdatacomp)
    - [getDataWeightComp()](#getdataweightcomp)
    - [getScenario(_modVersion, _scnGroup, _scnYear)](#getscenario_modversion-_scngroup-_scnyear)
    - [getMainScenarioDisplayName()](#getmainscenariodisplayname)
    - [getCompScenarioDisplayName()](#getcompscenariodisplayname)
    - [getMain()](#getmain)
    - [getComp()](#getcomp)
    - [isScenarioCompIncomplete()](#isscenariocompincomplete)
    - [getACode()](#getacode)
    - [getADisplayName()](#getadisplayname)
    - [getDCode()](#getdcode)
    - [getSelectedAggregator()](#getselectedaggregator)
    - [getFilterGroup()](#getfiltergroup)
    - [getFilterGroupArray()](#getfiltergrouparray)
    - [hideLayers()](#hidelayers)
    - [getLabelInfo()](#getlabelinfo)
    - [getRenderer()](#getrenderer)
    - [getAttributeRendererPath()](#getattributerendererpath)
    - [getPopupLayerName()](#getpopplayername)
    - [getPopupFeatureCode()](#getpopupfeaturecode)
    - [getPopupFeatureField()](#getpopupfeaturefield)
    - [initializeLayer()](#initializeLayer)
    - [toggleLabels()](#togglelabels)
    - [updateDisplay()](#updatedisplay)

## Dependencies

```javascript
require([
  "esri/layers/GeoJSONLayer",
  "esri/Graphic",
  "esri/layers/FeatureLayer",
  "esri/renderers/SimpleRenderer",
  "esri/renderers/visualVariables/ColorVariable",
  "esri/Color",
  "esri/PopupTemplate",
  "esri/widgets/Legend",
  "esri/rest/support/Query",
  "esri/widgets/Expand"
], function(GeoJSONLayer, Graphic, FeatureLayer, SimpleRenderer, ColorVariable, Color, PopupTemplate, Legend, Query, Expand) {
  // Now you can use Graphic inside this callback function
});
```

This script relies on several modules from the Esri ArcGIS API, including `GeoJSONLayer`, `Graphic`, `FeatureLayer`, `SimpleRenderer`, `ColorVariable`, `Color`, `PopupTemplate`, `Legend`, `Query`, and `Expand`.

## Class: VizMap

### Constructor
```javascript
constructor(data, layerTitle, modelEntity)
```
- **Parameters:**
  - `data`: An object containing configuration and data for the visualization.
  - `layerTitle`: The title of the layer to be displayed.
  - `modelEntity`: The parent model entity associated with this map.

The constructor initializes the VizMap instance, setting up layers, fetching GeoJSON data, and configuring the sidebar.

### Methods

#### afterUpdateSidebar()
```javascript
afterUpdateSidebar()
```
This method is called after the sidebar is updated. It triggers the update of the map display based on the new sidebar settings.

#### afterUpdateAggregator()
```javascript
afterUpdateAggregator()
```
This method is called after an aggregator is updated. It removes the current GeoJSON layer and adds a new one based on the selected aggregator.

#### generateIdFromText(text)
```javascript
generateIdFromText(text)
```
- **Parameters:**
  - `text`: The input text from which to generate an ID.
- **Returns:** A sanitized string that can be used as an ID.

This method generates a unique ID by converting the input text to lowercase and replacing non-alphanumeric characters with hyphens.

#### renderSidebar()
```javascript
renderSidebar()
```
Renders the sidebar associated with the map.

#### getScenarioMain()
```javascript
getScenarioMain()
```
- **Returns:** The main scenario object.

This method retrieves the main scenario based on the current configuration.

#### getScenarioComp()
```javascript
getScenarioComp()
```
- **Returns:** The comparison scenario object.

This method retrieves the comparison scenario based on the current configuration.

#### getDataMain()
```javascript
getDataMain()
```
- **Returns:** The data for the main scenario.

This method retrieves data for the main scenario, filtered by the current sidebar options.

#### getDataWeightMain()
```javascript
getDataWeightMain()
```
- **Returns:** The weighted data for the main scenario.

This method retrieves weighted data for the main scenario, filtered by the current sidebar options.

#### getDataComp()
```javascript
getDataComp()
```
- **Returns:** The data for the comparison scenario.

This method retrieves data for the comparison scenario, filtered by the current sidebar options.

#### getDataWeightComp()
```javascript
getDataWeightComp()
```
- **Returns:** The weighted data for the comparison scenario.

This method retrieves weighted data for the comparison scenario, filtered by the current sidebar options.

#### getScenario(_modVersion, _scnGroup, _scnYear)
```javascript
getScenario(_modVersion, _scnGroup, _scnYear)
```
- **Parameters:**
  - `_modVersion`: The version of the model.
  - `_scnGroup`: The group of the scenario.
  - `_scnYear`: The year of the scenario.
- **Returns:** The scenario object matching the given parameters.

This method retrieves a scenario object based on the provided version, group, and year.

#### getMainScenarioDisplayName()
```javascript
getMainScenarioDisplayName()
```
- **Returns:** A string representing the display name of the main scenario.

This method returns a formatted string combining the model version, scenario group, and year for the main scenario.

#### getCompScenarioDisplayName()
```javascript
getCompScenarioDisplayName()
```
- **Returns:** A string representing the display name of the comparison scenario.

This method returns a formatted string combining the model version, scenario group, and year for the comparison scenario.

#### getMain()
```javascript
getMain()
```
- **Returns:** The main scenario object.

This method retrieves the main scenario based on the current configuration.

#### getComp()
```javascript
getComp()
```
- **Returns:** The comparison scenario object.

This method retrieves the comparison scenario based on the current configuration.

#### isScenarioCompIncomplete()
```javascript
isScenarioCompIncomplete()
```
- **Returns:** `true` if the comparison scenario is incomplete, `false` otherwise.

This method checks if the comparison scenario is in the process of being defined, i.e., some values are not set to 'none'.

#### getACode()
```javascript
getACode()
```
- **Returns:** The selected attribute code.

This method retrieves the code for the selected attribute in the sidebar.

#### getADisplayName()
```javascript
getADisplayName()
```
- **Returns:** The display name of the selected attribute.

This method retrieves the display name for the selected attribute in the sidebar.

#### getDCode()
```javascript
getDCode()
```
- **Returns:** The code for the selected divider.

This method retrieves the code for the selected divider in the sidebar.

#### getSelectedAggregator()
```javascript
getSelectedAggregator()
```
- **Returns:** The selected aggregator object.

This method retrieves the selected aggregator from the sidebar.

#### getFilterGroup()
```javascript
getFilterGroup()
```
- **Returns:** The filter group object.

This method retrieves the filter group associated with the selected attribute.

#### getFilterGroupArray()
```javascript
getFilterGroupArray()
```
- **Returns:** An array of filter groups.

This method splits the filter group string into an array for easier processing.

#### hideLayers()
```javascript
hideLayers()
```
Hides the current layers on the map and removes the associated legend.

#### getLabelInfo()
```javascript
getLabelInfo()
```
- **Returns:** The label expression info object.

This method retrieves the label expression information from the attribute renderer.

#### getRenderer()
```javascript
getRenderer()
```
- **Returns:** The renderer object.

This method retrieves the renderer associated with the selected attribute.

#### getAttributeRendererPath()
```javascript
getAttributeRendererPath()
```
- **Returns:** The attribute renderer path object.

This method retrieves the appropriate attribute renderer path based on the current mode (main or compare).

#### getPopupLayerName()
```javascript
getPopupLayerName()
```
-

 **Returns:** The name of the popup layer.

This method retrieves the name of the layer to be displayed in the popup.

#### getPopupFeatureCode()
```javascript
getPopupFeatureCode()
```
- **Returns:** The code of the feature to be displayed in the popup.

This method retrieves the code of the feature to be displayed in the popup.

#### getPopupFeatureField()
```javascript
getPopupFeatureField()
```
- **Returns:** The field of the feature to be displayed in the popup.

This method retrieves the field of the feature to be displayed in the popup.

#### initializeLayer()
```javascript
initializeLayer()
```
Initializes the map layer based on the geometry type (polyline or polygon), adding the appropriate dummy features and configuring the renderer and popup templates.

#### toggleLabels()
```javascript
toggleLabels()
```
Toggles the visibility of labels on the map based on the state of a checkbox in the UI.

#### updateDisplay()
```javascript
updateDisplay()
```
Updates the map display by reinitializing the layers, applying the appropriate renderer, and updating the legend. This method handles both the main and comparison modes, aggregating data as necessary.

# viztrends.js Documentation

## Overview
The `viztrends.js` script is designed to visualize trends over time for different geographic data sets using the Esri ArcGIS API and Chart.js. The `VizTrends` class manages the data processing, chart creation, and user interface interactions for displaying trend data in a web application.

## Table of Contents
- [Dependencies](#dependencies)
- [Class: VizTrends](#class-viztrends)
  - [Constructor](#constructor)
  - [Methods](#methods)
    - [generateIdFromText(text)](#generateidfromtexttext)
    - [renderSidebar()](#rendersidebar)
    - [afterUpdateSidebar()](#afterupdatesidebar)
    - [afterUpdateAggregator()](#afterupdateaggregator)
    - [afterFilterUpdate()](#afterfilterupdate)
    - [getScenarioMain()](#getscenariomain)
    - [getScenario(_modVersion, _scnGroup, _scnYear)](#getscenario_modversion-_scngroup-_scnyear)
    - [getACode()](#getacode)
    - [getDCode()](#getdcode)
    - [getSelectedAggregator()](#getselectedaggregator)
    - [getAgNameFromAgId(id)](#getagnamefromagidid)
    - [getFilterGroup()](#getfiltergroup)
    - [getFilterGroupArray()](#getfiltergrouparray)
    - [getSegidOptions()](#getsegidoptions)
    - [createLineChart(aCode, labels, chartData, agIdsString)](#createlinechartaCode-labels-chartdata-agidsstring)
    - [getRandomColor(index)](#getrandomcolorindex)
    - [updateDisplay()](#updatedisplay)

## Dependencies

The script relies on several modules from the Esri ArcGIS API and Chart.js. These dependencies include:

- `GeoJSONLayer`
- `FeatureLayer`
- `Query`
- `Chart.js`

## Class: VizTrends

### Constructor
```javascript
constructor(data, modelEntity)
```
- **Parameters:**
  - `data`: An object containing configuration and data for the visualization.
  - `modelEntity`: The parent model entity associated with this visualization.

The constructor initializes the VizTrends instance, setting up the sidebar, scenario checker, and chart mode options.

### Methods

#### generateIdFromText(text)
```javascript
generateIdFromText(text)
```
- **Parameters:**
  - `text`: The input text from which to generate an ID.
- **Returns:** A sanitized string that can be used as an ID.

This method generates a unique ID by converting the input text to lowercase and replacing non-alphanumeric characters with hyphens.

#### renderSidebar()
```javascript
renderSidebar()
```
Renders the sidebar associated with the trends visualization. It also ensures that the scenario checker and mode select are properly linked to the VizTrends instance.

#### afterUpdateSidebar()
```javascript
afterUpdateSidebar()
```
This method is called after the sidebar is updated. It triggers the update of the chart display based on the new sidebar settings.

#### afterUpdateAggregator()
```javascript
afterUpdateAggregator()
```
This method is called after an aggregator is updated. It re-renders the sidebar and then updates the chart display.

#### afterFilterUpdate()
```javascript
afterFilterUpdate()
```
This method can be called after filters are updated to handle any additional logic that may be required. (Currently not implemented in detail.)

#### getScenarioMain()
```javascript
getScenarioMain()
```
- **Returns:** The main scenario object.

This method retrieves the main scenario based on the current configuration.

#### getScenario(_modVersion, _scnGroup, _scnYear)
```javascript
getScenario(_modVersion, _scnGroup, _scnYear)
```
- **Parameters:**
  - `_modVersion`: The version of the model.
  - `_scnGroup`: The group of the scenario.
  - `_scnYear`: The year of the scenario.
- **Returns:** The scenario object matching the given parameters.

This method retrieves a scenario object based on the provided version, group, and year.

#### getACode()
```javascript
getACode()
```
- **Returns:** The selected attribute code.

This method retrieves the code for the selected attribute in the sidebar.

#### getDCode()
```javascript
getDCode()
```
- **Returns:** The code for the selected divider.

This method retrieves the code for the selected divider in the sidebar.

#### getSelectedAggregator()
```javascript
getSelectedAggregator()
```
- **Returns:** The selected aggregator object.

This method retrieves the selected aggregator from the sidebar.

#### getAgNameFromAgId(id)
```javascript
getAgNameFromAgId(id)
```
- **Parameters:**
  - `id`: The ID of the aggregator.
- **Returns:** The name of the aggregator corresponding to the given ID.

This method retrieves the name of an aggregator based on its ID.

#### getFilterGroup()
```javascript
getFilterGroup()
```
- **Returns:** The filter group object.

This method retrieves the filter group associated with the selected attribute.

#### getFilterGroupArray()
```javascript
getFilterGroupArray()
```
- **Returns:** An array of filter groups.

This method splits the filter group string into an array for easier processing.

#### getSegidOptions()
```javascript
getSegidOptions()
```
- **Returns:** An array of segment ID options.

This method retrieves a list of segment IDs based on the current filter group.

#### createLineChart(aCode, labels, chartData, agIdsString)
```javascript
createLineChart(aCode, labels, chartData, agIdsString)
```
- **Parameters:**
  - `aCode`: The attribute code for the data to be visualized.
  - `labels`: An array of labels for the x-axis of the chart.
  - `chartData`: An object containing the data to be visualized.
  - `agIdsString`: A string of aggregator IDs.

This method creates a line chart using the provided data, labels, and attribute code. The chart is rendered using Chart.js, and it supports different modes, including regular, percent change, and absolute change.

#### getRandomColor(index)
```javascript
getRandomColor(index)
```
- **Parameters:**
  - `index`: The index used to select a color.
- **Returns:** A string representing a color in RGBA format.

This method generates a random color based on the provided index, used for differentiating between different lines on the chart.

#### updateDisplay()
```javascript
updateDisplay()
```
This method updates the chart display by processing the data, applying the selected filters and aggregators, and then rendering the updated chart. It handles different modes of data visualization (regular, percent change, absolute change) and manages data aggregation if necessary.
```