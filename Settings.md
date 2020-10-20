Settings can be used to configure the version and mods of the game, as well as defaults and bonuses used by the calculator. The settings menu can be opened by either the iron gear wheel in the upper left corner, or the "Settings" menu item in the navigation bar.

The 'trash' icon in the upper right corner of the settings menu can be used to effectively 'factory reset' the calculator, resetting all settings to defaults and clearing all data from the browser's local storage.

## Saved States

Saving states is an easy way to manage multiple separate factories or subfactories. If you've used bookmarks in the past for this purpose, this is intended to be easier to use. 

When you have a factory you want to save in the calculator, click on the 'pencil'. Give this factory state a name, and click the save button. Repeat as many times as necessary for different factories. At any time, select a saved item from this dropdown. The calculator should load all the saved settings as if you've loaded the url itself. The 'trash' button next to the dropdown allows you to delete old saved states, and it's also possible to save over an old saved state simply by clicking the save icon again. 

## Preset

This dropdown contains a few typical sets of settings that can be used to quickly get started. The default, 'Minimum', uses basic machines and no modules, while 'Modules' uses upgraded factory components and modules but no beacons. '8 Beacons' and '12 Beacons' simply add their respective number of beacons, filled with speed module 3.

## Recipes

### Base Recipe Set

By default, Factorio Lab uses the latest vanilla recipe set in Factorio. However, you can still use the last stable version of 0.16 or 0.17. In addition, Factorio Lab supports some "overhaul" mods as a base recipe set, such as Krastorio 2 and Pyanodons.

### Mod Recipe Sets

Smaller mods can be added as well, via checked list. While not technically a mod, the original built in "mod" to Factorio Lab adds direct support to add infinite research technologies as a product, which allows you to see the number of labs you need to consume that science in addition to the requirements of the rest of the factory.

### Disabled Recipes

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

### Inserter Capacity Bonus

This selection field allows specifying the current inserter capacity bonus. This only affects the Factory tab of the step details, where inserter counts per factory are calculated. Not all levels are available in this calculator, since the Factorio wiki only contains experimental data for capacity bonus 0 (min), 2, and 7 (max).

## Inserter Target

This selection field allows specifying the source and destination type for inserters. This only affects the Factory tab of the step details, where inserter counts per factory are calculated. If you are using requester chests, this should be set to "Chest." Note that this will not honor the specific belt chosen for each item type, since there is no experimental data available for modded belt types that might be in use.

## User Preferences

These settings are saved to the browser's local storage, and are not included in any shared links.

### Sort Steps

The default sort method for steps in both Factorio Lab and the Kirk McDonald calculator is depth first, which generally places steps close to the steps they feed into. The original sorting method for Factorio Lab, 'Breadth First' can also be selected. This method sorts by the distance from the final products, for example grouping all science products together when the final product is an infinite research.

### Flow Link Value

This setting only affects the links of the Sankey diagram in the Flow tab. There are many different options to weight these connections, that may be useful for different situations. 

### Theme

Use this selection to change from the default Dark Mode to Light Mode.