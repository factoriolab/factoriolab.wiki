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

The link will include the list of products, any modifications to specific items and recipes in the steps list, and the settings (excluding user preferences such as the columns settings).
