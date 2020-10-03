## Flow

The flow view gives a graphical visualization into the flow of your factory. This view uses a Sankey diagram to illustrate connections between the steps in your factory. On the left hand side are the raw ingredients coming into your factory, and on the right hand side are the end products.

Below the diagram there is a similar list view that will display a single expanded step at a time for a node that is clicked/selected in the diagram.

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

The link will include the list of products, any modifications to specific items and recipes in the steps list, and the settings (excluding user preferences such as the theme and visible columns).
