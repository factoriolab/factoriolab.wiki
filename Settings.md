Settings can be used to configure the version and mods of the game, as well as defaults and bonuses used by the calculator. The settings menu can be opened by either the iron gear wheel in the upper left corner, or the "Settings" menu item in the navigation bar.

The 'trash' icon in the upper right corner of the settings menu can be used to reset the settings to defaults, and also clears any settings that have been saved to the current browser's local storage.

## Recipes

### Base Recipe Set

By default, Factorio Lab uses the latest vanilla recipe set in Factorio. However, you can still use the last stable version of 0.16 or 0.17. In addition, Factorio Lab is intended to be expanded to support multiple "overhaul" mods as a base recipe set, such as Krastorio 2.

### Mod Recipe Sets

Smaller mods can be added via as well, via checked list. While not technically a mod, the original built in "mod" to Factorio Lab adds direct support to add infinite research technologies as a product, which allows you to see the number of labs you need to consume that science in addition to the requirements of the rest of the factory.

### Disable Recipes

Complex recipes can be enabled or disabled in this section. The most common use case for this is to select a specific oil recipe to use; basic, advanced, or coal liquefaction. However, especially with mods, it is important to manage which recipes are in use in your factory.

### Expensive

Expensive mode, or expensive recipes, can be enabled or disabled via this checkbox.

## Factory

### Factory Rank

This button allows specifying which factories are preferred. For example, you can specify to prefer Assembling machine 1 over Assembling machine 3, and the tool will use Assembling machine 1 wherever possible.

Clicking a factory in the "Preferred" list will remove it from the "Preferred" list, and clicking a factory in the "Not Preferred" list will add it to the end of the "Preferred" list. To completely reset this option, it may be simplest to move all factories into the "Not Preferred" list and then select factories in the order you prefer.

All factories that are listed "Not Preferred" are treated with the same rank, so if the preferred list is empty, the tool will simply pick the first allowed factory for each step.

### Module Rank

This button allows specifying which modules are preferred. For example, you can specify to prefer Productivity module 3 over Speed module 3, and the tool will use Productivity module 3 wherever possible. Note that in vanilla Factorio, this rank is generally only used to distinguish between productivity and speed/efficiency modules, since productivity modules are not allowed on all recipes.

Generally, this interface is similar to the [Factory Rank](#Factory-Rank) selection.

### Toggle Drill Modules

This toggle field allows specifying whether to use modules and beacons with mining drills. In general, mining fields do not use the same, if any, modules or beacons as the rest of the factory. By leaving this unchecked, modules and beacons will not be added to raw mining factories. To treat mining factories the same as all other factories, simply toggle this field by clicking it.

### Beacon

If multiple types of beacons are available, you can click on the beacon icon to select which beacon to use by default. If only one is available as in vanilla Factorio, the menu is not available but the icon will still be visible.

### Beacon Module

This button allows specifying the default preferred module to use in beacons in the factory.

### Beacon Count

This input field allows specifying the default number of beacons that affect each factory.

### Belt

This button allows specifying the default preferred belt in the factory.

### Fuel

This button allows specifying the preferred fuel in the factory, for use with burner factories like stone furnaces.

### Pipe Flow Rate

This establishes the expected flow rate in pipes, which is determined by the length of pipe between undergrounds. The [Factorio Wiki](https://wiki.factorio.com/Fluid_system#Pipelines) contains a table with values that can be entered here. This affects the number of pipes the tool will determine that you need of a particular fluid, which is shown in the Belt column of the steps.

## Display Rate

This setting affects all "Items" and "Cargo Wagons" numbers in the tool. By default, rates are displayed as # per minute, but this can be changed to # per second or # per hour.

## Precision

This setting controls the number of significant digits displayed in the tool. This can be configured separately for the Items, Belts, Factories, Power, and Pollution columns. Calculations internally use BigInt rationals, so it is also possible to display the values using fractions by selecting the "1/3" radio button on the right.

## Bonuses

### Mining Productivity Bonus

This input field allows specifying the current mining productivity bonus, which affects the number of mining factories that are required for a factory. Generally this is incremented by the mining productivity infinite research, and the current value can be checked in game.

### Research Speed Bonus

This selection field allows specifying the current research speed bonus, which is incremented by the research speed technologies in game. In vanilla Factorio, the highest level available is Research Speed 6.

## Theme

Use this selection to change from Dark Mode to Light Mode. Note that this setting is persisted to Local Storage, and will be used the next time you visit Factorio Lab. This setting is not included in the URL, so if you share a link to Factorio Lab, it will not affect the theme for anyone who uses that link.