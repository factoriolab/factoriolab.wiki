Settings can be used to configure the version and mods of the game, as well as defaults and bonuses used by the calculator. The settings menu can be opened using the tab to the right of "List" and "Flow".

The 'trash' icon in the upper right corner of the settings menu can be used to effectively 'factory reset' the calculator, resetting all settings to defaults and clearing all data from the browser's local storage.

## Saved states

Saving states is an easy way to manage multiple separate factories or subfactories. If you've used bookmarks in the past for this purpose, this is intended to be easier to use. 

When you have a factory you want to save in the calculator, click on the 'pencil'. Give this factory state a name, and click the save button. Repeat as many times as necessary for different factories. At any time, select a saved item from this dropdown. The calculator should load all the saved settings as if you've loaded the url itself. The 'trash' button next to the dropdown allows you to delete old saved states, and it's also possible to save over an old saved state simply by clicking the save icon again. 

## Recipes

### Base recipe set

By default, FactorioLab uses the latest vanilla recipe set in Factorio. However, you can still use the last stable version of 0.18 or 1.0. In addition, FactorioLab supports some "overhaul" mods as a base recipe set, such as Krastorio 2 and Pyanodons.

### Disabled recipes

Complex recipes can be enabled or disabled in this section. The most common use case for this is to select a specific oil recipe to use; basic, advanced, or coal liquefaction. However, especially with mods, it is important to manage which recipes are in use in your factory.

### Difficulty

Expensive mode, or expensive recipes, can be selected from this dropdown in place of Normal recipes.

## Display

### Columns & precision

This opens the same menu as the "gear" in the upper left of the List table. This dialog can be used to show and hide columns, as well as modify the precision settings for each column. Enter a number of decimals to display to a certain level of precision, or click the "Fractions" checkbox to display as a full rational or mixed value (reduced numerator and denominator).

### Display rate

This setting affects all "Items," "Wagons," and "Pollution" numbers in the tool. By default, rates are displayed as # per minute, but this can be changed to # per second or # per hour.

## Factory

### Preset

This dropdown contains a few typical sets of settings that can be used to quickly get started. The default, 'Minimum', uses basic machines and no modules, while 'Modules' uses upgraded factory components and modules but no beacons. '8 Beacons' and '12 Beacons' simply add their respective number of beacons, filled with speed module 3.

### Factory settings

The first row of this section indicates the overall defaults for modules in factories and beacons. The "+" to the right allows adding a new factory to the ranked preference list.

The order of factories specifies which factories are preferred. For example, if Assembling machine 1 is higher than Assembling machine 3, the calculator will use Assembling machine 1 wherever possible. Use the "up" icon to the right of a row to raise its rank in the list.

Click "-" to the left of a factory to remove it from the list of preferred factories. You can swap out a factory in the rank, for example swapping Assembling machine 1 for Assembling machine 3, by clicking its icon in the list and selecting a different factory. Each row also allows specifying preferred modules, beacon count, beacon type (if multiple are available), and beacon modules for the individual factory in that row. Note that when selecting modules, you may be prompted for an optional secondary module if the first module you select is limited to certain recipes. This can be used for example to specify to use productivity modules where available, and speed modules where productivity effects are disallowed.

### Default transport belt

This button allows specifying the default preferred belt in the factory.

### Default cargo and fluid wagons

In mods where multiple cargo wagons or fluid wagons exist, there is an option to specify the default cargo wagon and/or default fluid wagon.

### Chemical fuel

This button allows specifying the preferred chemical fuel in the factory, for use with burner factories like stone furnaces.

### Pipe flow rate

This establishes the expected flow rate in pipes, which is determined by the length of pipe between undergrounds. The [Factorio Wiki](https://wiki.factorio.com/Fluid_system#Pipelines) contains a table with values that can be entered here. This affects the number of pipes the tool will determine that you need of a particular fluid, which is shown in the Belt column of the steps.

## Inserter target

This selection field allows specifying the source and destination type for inserters. This only affects the Factory tab of the step details, where inserter counts per factory are calculated. If you are using requester chests, this should be set to "Chest." Note that this will not honor the specific belt chosen for each item type, since there is no experimental data available for modded belt types that might be in use.

## Bonuses

### Mining productivity

This input field allows specifying the current mining productivity bonus, which affects the number of mining factories that are required for a factory. Generally this is incremented by the mining productivity infinite research, and the current value can be checked in game.

### Research speed

This selection field allows specifying the current research speed bonus, which is incremented by the research speed technologies in game. In vanilla Factorio, the highest level available is Research Speed 6.

### Inserter capacity

This selection field allows specifying the current inserter capacity bonus. This only affects the Factory tab of the step details, where inserter counts per factory are calculated. Not all levels are available in this calculator, since the Factorio wiki only contains experimental data for capacity bonus 0 (min), 2, and 7 (max).