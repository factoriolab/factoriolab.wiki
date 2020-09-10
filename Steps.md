The steps list shows all the different items, recipes, and factories that are required to produce the products you've specified.

Once the products list is set, the list of steps to produce these products will be listed below the products list, in table format. The columns included are # of Items, Belts, Wagons, and Factories, and Beacons on those factories, Power, Pollution, and Link to break out that step. These columns can be shown or hidden using the "eye" button to the left of the columns list.

## Change Steps

Each step of the process is fully customizable.

- In order to ignore a specific item's inputs, simply select the item icon, and it will be greyed out to indicate that inputs to that item are being ignored. To include it, simply click it again.
- To change what belt to use to transport an item, select the belt icon, and choose a different belt. Note that this is not available for all items, such as fluids.
- To change what factory to use, select the factory icon, and choose a different factory. Note that this is not available for all items, such as items that can only be produced by one factory.
- To change what modules are used by the factories, either select the first module and your choice will be applied to all module slots, or choose other specific modules to swap out and use separate modules for each slot.
- To change what beacons are used by the factories, use the input field to select a number of beacons (if they are allowed for the type of factory in use), select modules to use inside the beacons, and if there are multiple types of beacons available, you can also pick the beacon to use by clicking on the beacon icon. 

If specific steps are modified, an "undo" icon will be available for each modified row and column, that can be used to reset an entire row or column back to the defaults.

## Step Details

At the far right of each row is an arrow/link icon. This "drill-down" link can be used to open a new tab of Factorio Lab with only that row's items as products.

To the left of most intermediate steps, there should be an down-arrow. Clicking on that arrow will expand additional information about that specific step.

- The first group of information shows what inputs go into this step, and what percentage of those items go into this step. For example, for an electronic circuit step, perhaps this would show that 50% of your iron plates are going into electronic circuits.
- The second group of information shows where the items in this step are going, and what percentage are going into each other step. For example, for the same electronic circuit step, this might show that 25% of your electronic circuits are going into advanced circuits.

## Other Step Features

The "download" icon in the upper right of the steps table can be used to download the current steps list as a CSV file. The list of columns in the file are limited to the columns that are currently visible in the steps table.

Steps are ordered by "depth," which is determined by how many levels that step is from the final products. For example in a steel production factory, steel would be depth "0", iron plates would be depth "1", and iron ore would be depth "3".

For items that do not have a simple recipe, or items that have multiple possible recipes, note that the recipe/factory that appears in a step may not appear to match up with the item in that step. Once the tool reaches a point that it needs to calculate these steps, it does so in bulk, and the recipes and items may not match up in the results. If this case occurs, setting the factory, modules, and beacons options on that step will actually apply those settings to the recipe shown in that row, not the item shown in that row.