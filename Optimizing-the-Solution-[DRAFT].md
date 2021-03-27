In factory games like [Factorio](https://factorio.com/) and [Dyson Sphere Program](https://store.steampowered.com/app/1366540/Dyson_Sphere_Program/), the objective is to mine raw resources, use those resources to craft items following a recipe, and use those items to discover more advanced items and recipes. Early in these games, the recipes and items involved are simple and do not require extensive planning, but as more items and recipes are unlocked, the production chain can become incredibly complicated. Factory calculators like FactorioLab are intended to help determine how many raw resources and factories are required to sustainably produce items at a certain rate. 

## Concepts

There are two important concepts in factory games that are important to understanding the math behind calculations: **items** and **recipes**. 

1. **Items** are the products and ingredients in factory games. Some items only exist as intermediates, and cannot do anything on their own, such as most raw resources. Some items can also serve a purpose in the game, such as fuel, transport belts, furnaces, assemblers, power generation, power distribution, etc.
1. **Recipes** are the ways in which players craft new, more advanced items in the game. Some items can be crafted by hand using a recipe, and other recipes can only be performed by specific factory buildings, like assemblers or furnaces. Recipes usually take a specific set of items as inputs, take a specific amount of time to perform, and produce a specific set of items as products. Recipes are often represented as a list of ingredients and an amount of time to craft to the left of an arrow, which points to the list of products on the right.

For example, in Factorio, a basic item is iron ore. Iron ore is a raw resource, meaning it is produced via a recipe that takes no items as inputs:

![Time](https://wiki.factorio.com/images/Time.png) (1 second) → ![Iron ore](https://wiki.factorio.com/images/thumb/Iron_ore.png/32px-Iron_ore.png) (1 iron ore)

This recipe can be crafted by hand, or by a mining drill. Iron ore is primarily used as an ingredient to produce iron plates, which use their own recipe:

![Time](https://wiki.factorio.com/images/Time.png) (3.2 seconds) + ![Iron ore](https://wiki.factorio.com/images/thumb/Iron_ore.png/32px-Iron_ore.png) (1 iron ore) → ![Iron plate](https://wiki.factorio.com/images/thumb/Iron_plate.png/32px-Iron_plate.png) (1 iron plate)

Iron plates cannot be crafted by hand, and must be produced in a furnace. Recipes can also include many inputs and outputs, such as one of the more complicated recipes in Factorio, advanced oil processing:

![Time](https://wiki.factorio.com/images/Time.png) (5 seconds) + ![Crude oil](https://wiki.factorio.com/images/thumb/Crude_oil.png/32px-Crude_oil.png) (100 crude oil) + ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) (50 water) → ![Heavy oil](https://wiki.factorio.com/images/thumb/Heavy_oil.png/32px-Heavy_oil.png) (25 heavy oil) + ![Light oil](https://wiki.factorio.com/images/thumb/Light_oil.png/32px-Light_oil.png) (45 light oil) + ![Petroleum gas](https://wiki.factorio.com/images/thumb/Petroleum_gas.png/32px-Petroleum_gas.png) (55 petroleum gas)

This recipe can only be crafted using a refinery.

## Recipe equations

You may notice that if you substitute the arrow for an equals sign, a recipe can easily be interpreted as an equation. Since time itself is not an actual item, to make this equation meaningful, we need to divide both sides by the amount of time and thus treat the numbers in equation as rates instead of a simple number of items. Hence, the iron ore recipe becomes:

0 = ![Iron ore](https://wiki.factorio.com/images/thumb/Iron_ore.png/32px-Iron_ore.png) (1 iron ore / second)

In this case, the left side is zero since the recipe takes no inputs. Likewise, the iron plate recipe becomes:

![Iron ore](https://wiki.factorio.com/images/thumb/Iron_ore.png/32px-Iron_ore.png) (5/16 iron ore / second) = ![Iron plate](https://wiki.factorio.com/images/thumb/Iron_plate.png/32px-Iron_plate.png) (5/16 iron plate / second)

Up to a certain point, these equations are relatively simple to solve. Many items can only be produced by a single recipe, and thus it only requires simple algebra to determine the number of items and recipes involved to produce items at a certain rate. In FactorioLab, if the products specified can only be produced by one recipe, these equations are solved directly as far down the production chain as possible. However, some items can be produced via multiple different recipes, and then it becomes more complex to determine which recipe, or often how many of each recipe, is optimal to produce the desired items while consuming less input.

## Recipe matrices

The canonical problem in Factorio is advanced oil processing and cracking, and will be used as the primary example of finding a solution. This problem usually involves at least five recipes and five items. The recipes are:

![Pumpjack](https://wiki.factorio.com/images/thumb/Pumpjack.png/32px-Pumpjack.png) **Crude oil (raw resource)**  
Crude oil production speed varies based on the resource on the map, but can be treated in a simplified form.  
![Time](https://wiki.factorio.com/images/Time.png) (1 second) → ![Crude oil](https://wiki.factorio.com/images/thumb/Crude_oil.png/32px-Crude_oil.png) (10 crude oil)

![Offshore pump](https://wiki.factorio.com/images/thumb/Offshore_pump.png/32px-Offshore_pump.png) **Water (raw resource)**  
![Time](https://wiki.factorio.com/images/Time.png) (1 second) → ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) (1200 water)

![Advanced oil processing](https://wiki.factorio.com/images/thumb/Advanced_oil_processing.png/32px-Advanced_oil_processing.png) **Advanced oil processing**  
![Time](https://wiki.factorio.com/images/Time.png) (5 seconds) + ![Crude oil](https://wiki.factorio.com/images/thumb/Crude_oil.png/32px-Crude_oil.png) (100 crude oil) + ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) (50 water) → ![Heavy oil](https://wiki.factorio.com/images/thumb/Heavy_oil.png/32px-Heavy_oil.png) (25 heavy oil) + ![Light oil](https://wiki.factorio.com/images/thumb/Light_oil.png/32px-Light_oil.png) (45 light oil) + ![Petroleum gas](https://wiki.factorio.com/images/thumb/Petroleum_gas.png/32px-Petroleum_gas.png) (55 petroleum gas)

![Heavy oil cracking](https://wiki.factorio.com/images/thumb/Heavy_oil_cracking.png/32px-Heavy_oil_cracking.png) **Heavy oil cracking**  
![Time](https://wiki.factorio.com/images/Time.png) (2 seconds) + ![Heavy oil](https://wiki.factorio.com/images/thumb/Heavy_oil.png/32px-Heavy_oil.png) (40 heavy oil) + ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) (40 water) → ![Light oil](https://wiki.factorio.com/images/thumb/Light_oil.png/32px-Light_oil.png) (30 light oil)

![Light oil cracking](https://wiki.factorio.com/images/thumb/Light_oil_cracking.png/32px-Light_oil_cracking.png) **Light oil cracking**  
![Time](https://wiki.factorio.com/images/Time.png) (2 seconds) + ![Light oil](https://wiki.factorio.com/images/thumb/Light_oil.png/32px-Light_oil.png) (30 light oil) + ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) (30 water) → ![Petroleum gas](https://wiki.factorio.com/images/thumb/Petroleum_gas.png/32px-Petroleum_gas.png) (20 petroleum gas)

Note that other recipes may also be involved, such as basic oil processing and coal liquefaction, but these will be ignored at this time.

These recipes can be organized into a matrix. This matrix should have columns for recipes, and rows for items. This creates a different set of equations, one equation for each item. For example, for crude oil:  
10 * ![Pumpjack](https://wiki.factorio.com/images/thumb/Pumpjack.png/32px-Pumpjack.png) - 100 * ![Advanced oil processing](https://wiki.factorio.com/images/thumb/Advanced_oil_processing.png/32px-Advanced_oil_processing.png) = # output ![Crude oil](https://wiki.factorio.com/images/thumb/Crude_oil.png/32px-Crude_oil.png)

Dividing the recipes by their recipe time, the full matrix looks like:

| | ![Pumpjack](https://wiki.factorio.com/images/thumb/Pumpjack.png/32px-Pumpjack.png) | ![Offshore pump](https://wiki.factorio.com/images/thumb/Offshore_pump.png/32px-Offshore_pump.png) | ![Advanced oil processing](https://wiki.factorio.com/images/thumb/Advanced_oil_processing.png/32px-Advanced_oil_processing.png) | ![Heavy oil cracking](https://wiki.factorio.com/images/thumb/Heavy_oil_cracking.png/32px-Heavy_oil_cracking.png) | ![Light oil cracking](https://wiki.factorio.com/images/thumb/Light_oil_cracking.png/32px-Light_oil_cracking.png) |
| -- | -- | -- | -- | -- | -- |
| ![Crude oil](https://wiki.factorio.com/images/thumb/Crude_oil.png/32px-Crude_oil.png) | 10 | 0 | -20 | 0 | 0 |
| ![Water](https://wiki.factorio.com/images/thumb/Water.png/32px-Water.png) | 0 | 1200 | -10 | -20 | -15 |
| ![Heavy oil](https://wiki.factorio.com/images/thumb/Heavy_oil.png/32px-Heavy_oil.png) | 0 | 0 | 5 | -20 | 0 |
| ![Light oil](https://wiki.factorio.com/images/thumb/Light_oil.png/32px-Light_oil.png) | 0 | 0 | 9 | 15 | -15 |
| ![Petroleum gas](https://wiki.factorio.com/images/thumb/Petroleum_gas.png/32px-Petroleum_gas.png) | 0 | 0 | 11 | 0 | 10 |