The steps list shows all the different items, recipes, and factories that are required to produce the products you've specified.

Once the products list is set, the list of steps to produce these products will be listed below the products list, in table format. The columns included are # of Items, Belts, Wagons, and Factories, and Beacons on those factories, Power, Pollution, and Link to break out that step. These columns can be shown or hidden using the "gear" button to the left of the columns list, or from the "Columns & Precision" button in Settings.

## Change Steps

Each step of the process is fully customizable.

- In order to ignore a specific item's inputs, simply select the item icon, and it will be greyed out to indicate that inputs to that item are being ignored. To include it, simply click it again.
- To change what belt to use to transport an item, select the belt icon, and choose a different belt. Note that this is not available for all items, such as fluids.
- For certain mod sets, you can select a different cargo wagon or fluid wagon by clicking the icon and selecting a new wagon type.
- To change what factory to use, select the factory icon, and choose a different factory. Note that this is not available for all items, such as items that can only be produced by one factory.
- To change what modules are used by the factories, either select the first module and your choice will be applied to all module slots, or choose other specific modules to swap out and use separate modules for each slot.
- To change what beacons are used by the factories, use the input field to select a number of beacons (if they are allowed for the type of factory in use), select modules to use inside the beacons, and if there are multiple types of beacons available, you can also pick the beacon to use by clicking on the beacon icon. 

If specific steps are modified, an "undo" icon will be available for each modified row and column, that can be used to reset an entire row or column back to the defaults.

## Step Details

At the far right of each row is an arrow/link icon. This "drill-down" link can be used to open a new tab of FactorioLab with only that row's items as products.

To the left of most intermediate steps, there should be an down-arrow. Clicking on that arrow will expand additional information about that specific step. This may include multiple different tabs:

- Inputs: This tab shows the inputs to the recipe represented in this step, for example the total amount of copper cable and iron going into the electronic circuit recipe
- Outputs: This tab shows the outputs of the recipe represented in this step, for example the amount of petroleum gas, light oil, and heavy oil produced by a refinery.
- Targets: This tab shows where the outputs of this recipe are going, for example this might show that some electronic circuits are going towards advanced circuits and some are going towards processing units
- Factory: This tab gives a representation of a single factory running this recipe. This includes each input ingredient and the outputs. For each input and output, this includes the amount of the given item, the number of belts required, and the number (and type) of inserters required for each factory. Inserter numbers, as noted, are based on experimental 0.18 data from the Factorio wiki.
- Recipes: For steps where the item has multiple different potential recipes, this tab shows what those recipes are, and these recipes can be enabled/disabled directly in this tab. Note that the full list of complex recipes can be enabled/disabled via the settings menu, but this can be a useful way to manage recipes directly for a specific item.

## CSV

The "download" icon in the upper right of the steps table can be used to download the current steps list as a CSV file. The list of columns in the file are limited to the columns that are currently visible in the steps table.