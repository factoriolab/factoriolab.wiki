## Hierarchy

The hierarchy is a unique view into your factory. At the center of the sunburst diagram are all the end products of your factory shown as arcs in a circle. One step out from each of these arcs are the inputs to that product, and so on for each arc until the raw materials are reached.

Note that in factories that use complex recipes such as oil calculations, the hierarchy will not be available for those oil recipes.

Below the sunburst there is a list of steps for the currently selected node, which is the root by default. Only the steps one level below the current node are shown, so the steps specifically for the products of your factory would be shown.

To drill down, select a different arc. The list of steps will be updated to show what is required for that specific node. It is possible to drill down multiple levels at once.

To drill back up one level, click the circle in the very center of the diagram. To drill back up directly to the root, simply click on the currently selected node a second time.

Above the sunburst diagram, there is also a list of breadcrumbs that can be used to navigate to specific nodes in the hierarchy.

## Tooltips

Tooltips are available on most icons, and will show different information depending on context.

- Item - Name
- Beacon - Effectivity, # of modules supported, range, and power consumption
- Belt - Speed
- Factory - Speed, # of modules supported, power consumption, and pollution
- Module - Effects of the module
- Recipe - Time, inputs, and outputs of the recipe

## Link Sharing

The settings and products of Factorio Lab are persisted using a hash in the URL. For simple factories this may be shown in plain text, but for complex settings this is zipped/encoded to reduce the size of the string. Note that the encoded url can be converted back to plain text by use of atob and inflate.

The link will include the list of products, any modifications to specific items and recipes in the steps list, and the settings (excluding only the Theme).
