# 1.12.2
Config file is saved at {minecraft_home}/config/fluidtank.cfg

1. RemoveRecipe
    * True to remove all recipe to create tank. Use other mod to add more hard recipe.

2. enableOldRender
    * False to enable old render. A tank as an item seems to contain no fluids. Tanks in world shows their content. Left is False, right True.
    ![](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/combined_config.png)

3. OreName
    * Change the items to craft tanks. This accepts only OreDictionary names. See the default values. If you set wrong value, the recipe will be disabled.

4. showInvisibleTankInTab
    * You can get invisible tank from creative tabs.

# 1.16.5
Config file is saved at config/fluidtank-common.toml

## common
### `showTOP` [default=true]
Whether the mod(The One Prove) shows the information of tanks. If true, information of content, capacity, amount of holding fluid, comparator output will be shown in TOP tooltip.

### `debug` [default=false]
In debug mode, the transfer of fluid via tanks is logged.

### `showToolTipOnMods` [default=true]
The same as `showTOP` except this entry is for HWYLA.

### `enablePipeRainbowRenderer` [default=false]
If true, the pipes will be rainbow!

### `pipeColor` [default=-251658241]
The default color of pipes.

### `showInvisibleTankInTab` [default=false]
If false(default), the invisible tanks will not be in creative tabs and JEI. You can get the items by crafting normal tank even if this entry is false.

### `enableFluidSupplier` [default=false]
If true, you can use fluid supplier, which can output infinite water. It sometimes break the difficulty of modpacks so default value is false.

### `RemoveRecipe` [default=false]
If true, all tank recipes in this mod will not be loaded.

## common.recipe
### `usableInvisibleInRecipe` [default=true]
If true, you can use invisible tanks as the ingredient of next tier tank. If false, you can't use the tanks as ingredient and the recipe to convert normal <-> invisible is disabled.

### `easyRecipe` [default=false]
If true, the recipes of Wood Tank and pipes are changed to easy one.

### `usableUnavailableTankInRecipe` [default=true]
If false, tanks that don't have enough material(copper, bronze, etc) can't be used in recipes for next tier.

