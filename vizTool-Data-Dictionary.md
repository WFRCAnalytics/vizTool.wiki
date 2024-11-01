# Introduction
This documentation provides a detailed overview of the key configuration files used in your app, including `scenarios.json`, `app.json`, `attributes.json`, and `aggregators.json`. These files define how scenarios, trends, attributes, and geographic aggregators are structured and displayed in the app. Understanding the structure and fields of these JSON files is essential for managing and customizing the app's user interface and data visualization capabilities.

# Contents
- **[app.json](#appjson)**
  - [Overview](#overview-1)
  - [Structure](#structure-1)
  - [Fields in templateSettings](#key-fields-in-templatesettings)
  - [Usage](#usage-1)
- **[attributes.json](#attributesjson)**
  - [Overview](#overview-2)
  - [Structure](#structure-2)
  - [Fields and Sections](#key-fields-and-sections)
  - [Example Renderers](#example-renderers)
  - [Usage](#usage-2)
- **[aggregators.json](#aggregatorsjson)**
  - [Overview](#overview-3)
  - [Structure](#structure-3)
  - [Fields and Sections](#key-fields-and-sections-1)
  - [Example Aggregators](#example-aggregators)
  - [Usage](#usage-3)
- **[scenarios.json](#scenariosjson)**
  - [Overview](#overview)
  - [Structure](#structure)
  - [Key Sections and Fields](#key-sections-and-fields)
  - [Usage](#usage)

---

This version keeps your original structure and explanations while incorporating the new elements of the `scenarios.json` file and using Markdown formatting for clarity.

# `app.json`

## Overview
The `app.json` file serves as the configuration blueprint for your app’s user interface, specifically defining how different datasets are visualized through menus, submenus, and templates. It allows you to customize what data is presented, how it is displayed, and how users can interact with it.

## Structure
The `app.json` is organized hierarchically:

- **`title`**: The primary title of the app (e.g., "vizTool for wf-tdm v9.1").
- **`subtitle`**: Secondary title or version information (e.g., "v24.10.29 beta").

- **`splash`**
  Configuration for the splash screen that appears when the app is loaded.
  - **`title`**: Title displayed in the splash screen.
  - **`textHtml`**: Detailed HTML content, including notices, links, and instructions.
  - **`on`**: Controls whether the splash screen is displayed (`true` or `false`).

- **`checkboxesSelector`**
  Configuration for the checkboxes used in the app.
  - **`numOptionsForCheckAllButton`**: Threshold of number of options to enable the "Check All" button.
  - **`textCheckAll`**: Text displayed for the "Check All" button.
  - **`textUncheckAll`**: Text displayed for the "Uncheck All" button.

- **`onOpen`**
  Configuration for the app’s state when it is first opened.
  - **`menuItem`**: The default menu item selected upon opening.
  - **`modelEntity`**: The default model entity displayed upon opening.
  - **`centerMap`**: The initial center point of the map.
    - **`lat`**: Latitude of the center point.
    - **`lon`**: Longitude of the center point.
  - **`zoomMap`**: The zoom level of the map when the app is opened.

- **`menuItems`**: This is the top-level array that contains the main menu categories.
  - **`menuText`**: The text that will be displayed for this main menu item in the UI.
  - **`menuIconStart`**: The icon associated with this menu item, typically a small visual indicator (e.g., `driving-distance` for transportation-related items).
  - **`modelEntities`**: This array contains the submenu items under each main menu. Each submenu represents a specific data visualization option.
    - **`submenuText`**: The label text that appears in the submenu.
    - **`submenuIconStart`**: The icon associated with this submenu item.
    - **`template`**: The type of visualization template used for this submenu item. Common types include:
      - **`vizMap`**: For map-based visualizations.
      - **`vizTrends`**: For trend analysis visualizations.
      - **`vizComingSoon`**: Placeholder for future visualizations.
    - **`templateSettings`**: A detailed configuration object that specifies how the data is displayed within the chosen template.

## Fields in `templateSettings`
The `templateSettings` object contains various properties that control the visualization’s behavior and appearance:

- **`jsonFileName`**: The name of the JSON file that contains the data for the visualization. This file is typically pre-processed and structured to meet the app’s requirements.
  
- **`baseGeoJsonKey`**: The key in the GeoJSON that matches the data to the map’s features. This is crucial for ensuring the correct data is linked to the appropriate geographic feature.
  
- **`baseGeoJsonId`**: The unique identifier within the GeoJSON file that corresponds to individual features, such as a road segment or a traffic analysis zone (TAZ).
  
- **`geometryType`**: Specifies the type of geometry used in the visualization:
  - **`polyline`**: For line geometries, like road segments.
  - **`polygon`**: For area geometries, like zones or regions.
  
- **`popupTitle`**: The title displayed in the popup window when a user clicks on a feature on the map. This typically summarizes the data being viewed.
  
- **`attributeTitle`**: The title displayed above the attributes section in the UI. It provides context for the data being shown (e.g., “Roadway Segment Attributes”).
  
- **`attributeInfoTextHtml`**: HTML content providing detailed explanations of the attributes. This helps users understand the significance of the data points.
  
- **`attributeSelected`**: The attribute that is selected by default when the visualization is first loaded.
  
- **`attributes`**: An array of attribute codes that are available for the user to select and view. Each code corresponds to a specific data point in the visualization. See details in `attributes.json`.
  
- **`filters`**: This array defines the filtering options available to users, allowing them to refine the data displayed based on specific criteria.

## Usage
This structured configuration is crucial for managing complex datasets and their visual representation in your app. Each `menuItem` defines a broad category of data, like transportation or socioeconomics, while the submenus allow users to drill down into specific visualizations, such as road segments, transit trends, or socio-economic metrics.

- **Menus and Submenus**: Organize the user interface and provide easy navigation through different datasets.
- **Templates**: Define how the data is visualized, whether as maps, trends, or other formats.
- **Attributes and Filters**: Give users control over what data they see and how it’s presented, enabling a customized and meaningful exploration of the data.

# `attributes.json`

## Overview
The `attributes.json` file defines how specific attributes of features (such as lanes, speed, or worker counts) are visualized within your app. It contains configuration settings for rendering these attributes on a map, including symbolization rules, label expressions, and how changes in the attributes are displayed.

## Structure
The `attributes.json` is organized by attribute codes, where each code corresponds to a specific feature attribute. For each attribute, there is a configuration that defines how it is displayed under different conditions.

## Fields and Sections

### 1. Attribute Code (`"aLanes"`, `"aFt"`, `"aCap1HL"`, etc.)
Each attribute is identified by a unique code, such as `"aLanes"` for the number of lanes, `"aFt"` for functional type, or `"aCap1HL"` for capacity per hour per lane.

- **`aDisplayName`**: This is the user-friendly name of the attribute that will be displayed in the app (e.g., `"Lanes"`, `"Functional Type"`).
  
- **`rendererCollection`**: This is the core section where different rendering options for the attribute are defined. It includes different rendering contexts such as `"main"`, `"compare_abs"`, and `"compare_pct"`.

### 2. `rendererCollection`
The `rendererCollection` defines how the attribute is rendered under different contexts. The key contexts include:

- **`main`**: The primary renderer for the attribute, used to display the attribute’s value in a typical view.
- **`compare_abs`**: A renderer used to display absolute changes in the attribute’s value, comparing different scenarios or time periods.
- **`compare_pct`**: A renderer used to display percentage changes in the attribute’s value.

Each renderer includes the following key fields:

- **`name`**: The name of the renderer, describing the context or purpose of the visualization (e.g., `"Number of Lanes"`, `"Change in Lanes"`).
  
- **`field`**: Specifies the field in the data from which the attribute values are derived (usually `"dVal"`).
  
- **`labelExpressionInfo`**: An expression used to format how the attribute value is displayed as a label. This often involves conditional formatting or converting values to a specific format (e.g., adding commas for thousands separators).
  
- **`classBreakInfos`**: An array of class breaks that define how different ranges of attribute values are visualized.
  - **`minValue`** and **`maxValue`**: Define the range of values for the class.
  - **`symbol`**: Specifies the symbolization for features that fall within the class, such as color, line width, and type (e.g., `"simple-line"` for line features, `"simple-fill"` for polygon features).
  - **`label`**: The label that describes the class break (e.g., `"3 Lanes or Less"`, `"4 to 5 Lanes"`).

- **`defaultSymbol`**: Defines the default symbol for features that do not fall into any of the defined class breaks.
  
- **`defaultLabel`**: The label used for features that fall outside of the defined class breaks.

## Example Renderers

### **`aLanes`** (Lanes)
- **`main`**: Displays the number of lanes with different line widths and colors depending on the number of lanes (e.g., gray for 3 lanes or less, red for 12-13 lanes).
- **`compare_abs`**: Displays the change in the number of lanes, with colors ranging from red for decreases to green for increases.
- **`compare_pct`**: Displays the percentage change in the number of lanes, with a gradient from red (negative change) to green (positive change).

### **`aFfSpd`** (Free-flow Speed)
- **`main`**: Visualizes the free-flow speed with color coding from blue (slowest) to red (fastest).
- **`compare_abs`**: Shows the absolute change in free-flow speed, with blue indicating an increase and red a decrease.
- **`compare_pct`**: Displays percentage changes in speed, using a similar color scheme to indicate the magnitude of change.

## Usage
The `attributes.json` file is crucial for defining how different data attributes are visualized within your app. It allows you to:

- **Customize Visualization**: Define specific visualization rules based on the attribute’s value, including different colors, line widths, and labels for different ranges of values.
- **Compare Scenarios**: Use the `compare_abs` and `compare_pct` renderers to visualize changes between scenarios or over time, helping users quickly identify significant differences.
- **Enhance User Understanding**: Provide clear, formatted labels that help users interpret the data more easily, with expressions that ensure consistency in how numbers are displayed.

This structured approach ensures that data is presented in a meaningful and visually intuitive way, enabling users to make informed decisions based on the visualized attributes.

# `aggregators.json`

## Overview
The `aggregators.json` file defines the different geographic aggregators used in your app. Aggregators are geographic boundaries or zones such as Traffic Analysis Zones (TAZ), cities, districts, or counties. They help in grouping and summarizing data based on these predefined geographic units, making it easier to analyze patterns and trends across different spatial scales.

## Structure
The `aggregators.json` is organized by aggregator codes (e.g., `"TAZID"`, `"CITY_NAME"`, `"DISTSML"`). Each aggregator includes configuration details such as its display name, the corresponding GeoJSON key, and the field used to label the geographic units.

## Fields and Sections

### Aggregator Code (`"TAZID"`, `"CITY_NAME"`, `"DISTSML"`, etc.)
Each geographic unit is identified by a unique aggregator code, which serves as the key for its configuration.

- **`agTitleText`**: The title or label of the aggregator, which will be displayed in the app’s UI (e.g., `"TAZ"`, `"City"`, `"Small District"`).

- **`agGeoJsonKey`**: The key used to reference the corresponding GeoJSON file that contains the geographic boundaries for this aggregator. This key must match the one used in the `scenarios.json` to ensure correct mapping.

- **`agCodeLabelField`**: The field within the GeoJSON file that contains the labels for the geographic units (e.g., `"TAZID"` for TAZs, `"CITY_NAME"` for cities). This is the attribute used to display the name of each unit in the app.

- **`agSelected`** (Optional): Specifies the default selected values for the aggregator. It can be an array of one or more selected values (e.g., `"35"` for a specific county, `"WFRC"` for a planning area).

- **`agOptions`** (Optional): An array of options for aggregators that allow user selection between different values (e.g., `"MAG"` or `"WFRC"` for planning areas, `"EFA"` or `"Non-EFA"` for Equity Focus Areas). Each option includes:
  - **`value`**: The internal value used to identify the option.
  - **`label`**: The display label for the option, shown in the UI.

## Example Aggregators

### **`TAZID`** (Traffic Analysis Zone)
- **`agTitleText`**: `"TAZ"` - Displays "TAZ" as the label in the UI.
- **`agGeoJsonKey`**: `"taz"` - Links to the `"taz"` GeoJSON file.
- **`agCodeLabelField`**: `"TAZID"` - Uses the `"TAZID"` field from the GeoJSON to label the TAZs.

### **`PLANAREA`** (Planning Area)
- **`agTitleText`**: `"Plan Area"` - Displays "Plan Area" as the label in the UI.
- **`agSelected`**: `["WFRC"]` - Preselects the `"WFRC"` planning area.
- **`agCodeLabelField`**: `"PLANAREA"` - Uses the `"PLANAREA"` field from the data to label the planning areas.
- **`agOptions`**: An array that allows users to choose between `"MAG"` and `"WFRC"` planning areas.

## Usage
The `aggregators.json` file is essential for

 defining how geographic data is grouped and summarized in your app. It allows you to:

- **Define Geographic Units**: Specify different types of geographic boundaries or zones (e.g., TAZ, city, district) for data aggregation and analysis.
- **Link to GeoJSON Data**: Ensure that the correct geographic data is used for mapping and analysis by linking aggregators to their corresponding GeoJSON files.
- **Customize User Selections**: Preselect specific geographic units or allow users to choose between different options, enabling flexible data exploration based on user needs.

This structured approach ensures that your app can effectively handle and present data at various geographic scales, providing users with powerful tools for spatial analysis.

---

# `dividers.json`

## Overview

This file defines various geographic and socioeconomic dividers used in the application for segmenting and analyzing data. Each divider entry includes metadata that specifies the associated data source, identifiers, and display characteristics.

Each entry is indexed with the divider key.

## Fields

- `jsonName`: The associated JSON file name that contains the data for this divider.
- `baseGeoJsonKey`: The primary key field for the GeoJSON data feature, used to reference spatial data.
- `baseGeoJsonId`: The unique identifier field within the GeoJSON data for each feature.
- `attributeCode`: The specific code for the attribute in the data, representing the type of information this divider provides.
- `alias`: A user-friendly name or description for the attribute.
- `legendSuffix`: Text appended to the legend for this attribute, describing the unit or category.
- `filter`: Any filters applied to this attribute (an empty string indicates no filter is applied).

---

# `filters.json`

The json is indexed by the filter code.

  - **`alias`**: The user-friendly name or label of the filter.
  - **`fWidget`**: The type of UI element used to interact with the filter (e.g., dropdown, checkboxes).
  - **`fSelected`**: The default value(s) selected for this filter when the visualization is loaded.
  - **`fOptions`**: An array of options that the filter provides for the user to select from.
  - **`fOptionsJson`**: If the filter options are dynamically loaded, this specifies the JSON file from which to load the options.
  - **`fOptionValue`**: The value used internally for the filter option.
  - **`fOptionName`**: The display name for the filter option, shown to the user.
  - **`fOptionSubAg`**: Sub-aggregation is grouping of filter options further via a select widget.
  - **`subAgDisplayName`**: The label for the sub-aggregation widget.
  - **`subAgSelected`**: Selected sub-aggregation options
  - **`subAgOptions`**: Sub-aggregation options in a value/label format

---

# `scenarios.json`

## Overview
The `scenarios.json` file is a key configuration file that defines the various models, scenarios, and trends used in your app. It specifies the initial scenario selection, available trends, and the detailed configuration of each scenario, including the associated GeoJSON files and trend codes.

## Structure
The `scenarios.json` is organized into four main sections:

- **`initial_select`**: Defines the default scenario selected when the app is first loaded.
- **`models`**: Contains the different models available, each associated with specific GeoJSON files used for mapping and visualization.
- **`trends`**: Lists the trends available for analysis within the app, including whether they should be displayed by default.
- **`scenarios`**: Contains detailed information about each scenario, including the associated trends and scenario-specific settings.

## Sections and Fields

### 1. `initial_select`
This section specifies the scenario that is initially selected when the app starts.

- **`modVersion`**: The version identifier of the model or scenario, typically a unique string.
- **`scnGroup`**: The group or category to which this scenario belongs (e.g., `Build_Phase1`).
- **`scnYear`**: The year associated with this scenario, indicating the timeframe for the data (e.g., `2050`).

### 2. `models`
This section defines the different models available, each associated with specific GeoJSON files.

- **`modVersion`**: The version identifier of the model (e.g., `"v910_20240807"`).
- **`geojsons`**: A collection of GeoJSON files linked to this model, used for mapping and visualizations.
  - **`segment`**: GeoJSON file for road segments or other linear features.
  - **`taz`**: GeoJSON file for Traffic Analysis Zones (TAZ).
  - **`city`**: GeoJSON file for city boundaries or related areas.
  - **`distSml`**: GeoJSON file for small district boundaries.
  - **`distMed`**: GeoJSON file for medium district boundaries.
  - **`distLrg`**: GeoJSON file for large district boundaries.
  - **`distSup`**: GeoJSON file for super district boundaries.

### 3. `trends`
This section defines the trends available for analysis. Each trend can be toggled on or off by default.

- **`scnTrendCode`**: A unique code identifying the trend (e.g., `BRT` for Bus Rapid Transit).
- **`displayName`**: The name of the trend as it will be displayed in the app’s UI.
- **`displayByDefault`**: A boolean value (`true` or `false`) indicating whether this trend should be displayed by default when the app loads.

### 4. `scenarios`
This section provides detailed configurations for each scenario. Each scenario includes:

- **`modVersion`**: The version identifier of the model or scenario, matching the one used in `initial_select`.
- **`scnGroup`**: The group or category this scenario belongs to (e.g., `Build_Phase1`, `NoBuild_Phase1`).
- **`scnYear`**: The year associated with this scenario.
- **`scnTrendCodes`**: An array of trend codes that are relevant to this scenario. These codes link back to the trends defined in the `trends` section.

## Usage
This configuration file is essential for managing and displaying different scenarios and trends within your app. It allows you to:

- **Preselect Scenarios**: Define which scenario is loaded by default when the user first interacts with the app.
- **Control Trend Display**: Specify which trends are available and whether they should be displayed by default.
- **Link GeoJSON Files**: Associate each scenario with the correct GeoJSON files for accurate mapping and visualization.
- **Manage Scenarios**: Group scenarios by category (e.g., `Build`, `NoBuild`), making it easier to compare different planning or analysis outcomes.

By organizing scenarios and trends in this manner, the `scenarios.json` file ensures that the app is flexible, easy to navigate, and capable of handling complex datasets for analysis and decision-making.
