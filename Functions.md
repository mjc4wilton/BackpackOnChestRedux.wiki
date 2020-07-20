Links on the function name on each page will bring you directly to the file. The commented header at the top of each file should answer any questions regarding the implementation of a function.

# List of Functions:
### Actions:
#### [bocr_main_fnc_actionOnBack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionOnBack.sqf)
#### [bocr_main_fnc_actionOnChest](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionOnChest.sqf)
#### [bocr_main_fnc_actionSwap](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionSwap.sqf)
### Items:
#### [bocr_main_fnc_addItemToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addItemToChestpack.sqf)
#### [bocr_main_fnc_addMagToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addMagToChestpack.sqf)
#### [bocr_main_fnc_canAddItemToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_canAddItemToChestpack.sqf)
#### [bocr_main_fnc_clearAllItemsFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_clearAllItemsFromChestpack.sqf)
#### [bocr_main_fnc_itemMass](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_itemMass.sqf)
#### [bocr_main_fnc_removeItemFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeItemFromChestpack.sqf)
#### [bocr_main_fnc_removeMagFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeMagFromChestpack.sqf)
### Utility:
#### [bocr_main_fnc_addChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addChestpack.sqf)
#### [bocr_main_fnc_chestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpack.sqf)
#### [bocr_main_fnc_chestpackContainer](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackContainer.sqf)
#### [bocr_main_fnc_chestpackLoadout](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackLoadout.sqf)
#### [bocr_main_fnc_chestpackVariables](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackVariables.sqf)
#### [bocr_main_fnc_removeChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeChestpack.sqf)



# Summary of Functions:
## bocr_main:
### [bocr_main_fnc_actionOnBack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionOnBack.sqf)
Transfers the backpack from the unit's chest to the unit's back.

### [bocr_main_fnc_actionOnChest](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionOnChest.sqf)
Transfers the backpack from the unit's back to the unit's chest.

### [bocr_main_fnc_actionSwap](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_actionSwap.sqf)
Swaps the unit's backpacks on their chest and back.

### [bocr_main_fnc_addChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addChestpack.sqf)
Creates and draws a chestpack on a unit given certain parameters.

### [bocr_main_fnc_addItemToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addItemToChestpack.sqf)
Adds an item to a chestpack given the chestpack has enough space for the item.

### [bocr_main_fnc_addMagToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_addMagToChestpack.sqf)
Adds a partially filled magazine to the chestpack of a unit. Does not check if the backpack has enough space.

### [bocr_main_fnc_canAddItemToChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_canAddItemToChestpack.sqf)
Checks if an item can fit in a chestpack.

### [bocr_main_fnc_chestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpack.sqf)
Returns the classname of a unit's chestpack.

### [bocr_main_fnc_chestpackContainer](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackContainer.sqf)
Returns the physical chestpack attached to the unit.

### [bocr_main_fnc_chestpackLoadout](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackLoadout.sqf)
Returns the partial [Unit Loadout Array](https://community.bistudio.com/wiki/Unit_Loadout_Array) which stores all items in the unit's chestpack.

### [bocr_main_fnc_chestpackVariables](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_chestpackVariables.sqf)
Returns the two-dimensional array used to store variables and values associated with the chestpack.

### [bocr_main_fnc_clearAllItemsFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_clearAllItemsFromChestpack.sqf)
Clears all items in a unit's chestpack.

### [bocr_main_fnc_itemMass](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_itemMass.sqf)
Returns the item mass of a given item.

### [bocr_main_fnc_removeChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeChestpack.sqf)
Removes and deletes a unit's chestpack.

### [bocr_main_fnc_removeItemFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeItemFromChestpack.sqf)
Removes an item from a chestpack given it is in the chestpack.

### [bocr_main_fnc_removeMagFromChestpack](https://github.com/mjc4wilton/BackpackOnChestRedux/blob/master/addons/main/functions/fnc_removeMagFromChestpack.sqf)
Removes a magazine from a chestpack with a certain ammo count given it is in the chestpack.