# scenarios.json

# scenario-trends.json

## `app.json` Structure and Fields

### Overview
The `app.json` file serves as the configuration blueprint for your app’s user interface, specifically defining how different datasets are visualized through menus, submenus, and templates. It allows you to customize what data is presented, how it is displayed, and how users can interact with it.

### Structure
The `app.json` is organized hierarchically:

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

### Key Fields in `templateSettings`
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
  
- **`attributes`**: An array of attribute codes that are available for the user to select and view. Each code corresponds to a specific data point in the visualization.
  
- **`filters`**: This array defines the filtering options available to users, allowing them to refine the data displayed based on specific criteria.
  - **`fCode`**: A unique code identifying the filter.
  - **`fName`**: The user-friendly name or label of the filter.
  - **`fWidget`**: The type of UI element used to interact with the filter (e.g., dropdown, checkboxes).
  - **`fSelected`**: The default value(s) selected for this filter when the visualization is loaded.
  - **`fOptions`**: An array of options that the filter provides for the user to select from.
  - **`fOptionsJson`**: If the filter options are dynamically loaded, this specifies the JSON file from which to load the options.
  - **`fOptionValue`**: The value used internally for the filter option.
  - **`fOptionName`**: The display name for the filter option, shown to the user.
  - **`fUserModifiable`**: A boolean indicating whether the user can modify the filter selection or if it’s fixed.

### Usage
This structured configuration is crucial for managing complex datasets and their visual representation in your app. Each `menuItem` defines a broad category of data, like transportation or socioeconomics, while the submenus allow users to drill down into specific visualizations, such as road segments, transit trends, or socio-economic metrics.

- **Menus and Submenus**: Organize the user interface and provide easy navigation through different datasets.
- **Templates**: Define how the data is visualized, whether as maps, trends, or other formats.
- **Attributes and Filters**: Give users control over what data they see and how it’s presented, enabling a customized and meaningful exploration of the data.