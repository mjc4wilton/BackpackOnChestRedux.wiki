# List of Functions:
## Actions:
### [bocr_main_fnc_actionOnBack](https://github.com/mjc4wilton/BackpackOnChestRedux/wiki/bocr_main_fnc_actionOnBack)
### [bocr_main_fnc_actionOnChest](https://github.com/mjc4wilton/BackpackOnChestRedux/wiki/bocr_main_fnc_actionOnChest)
### [bocr_main_fnc_actionSwap](https://github.com/mjc4wilton/BackpackOnChestRedux/wiki/bocr_main_fnc_actionSwap)
## Items:
### bocr_main_fnc_addItemToChestpack
### bocr_main_fnc_addMagToChestpack
### bocr_main_fnc_canAddItemToChestpack
### bocr_main_fnc_clearAllItemsFromChestpack
### bocr_main_fnc_itemMass
### bocr_main_fnc_removeItemFromChestpack
### bocr_main_fnc_removeMagFromChestpack
## Utility:
### bocr_main_fnc_addChestpack
### bocr_main_fnc_chestpack
### bocr_main_fnc_chestpackContainer
### bocr_main_fnc_chestpackLoadout
### bocr_main_fnc_chestpackVariables
### bocr_main_fnc_removeChestpack



# Summary of Functions:
## bocr_main:
### bocr_main_fnc_actionOnBack
Transfers the backpack from the unit's chest to the unit's back.

### bocr_main_fnc_actionOnChest
Transfers the backpack from the unit's back to the unit's chest.

### bocr_main_fnc_actionSwap
Swaps the unit's backpacks on their chest and back.

### bocr_main_fnc_addChestpack
Creates and draws a chestpack on a unit given certain parameters.

### bocr_main_fnc_addItemToChestpack
Adds an item to a chestpack given the chestpack has enough space for the item.

### bocr_main_fnc_addMagToChestpack
Adds a partially filled magazine to the chestpack of a unit. Does not check if the backpack has enough space.

### bocr_main_fnc_canAddItemToChestpack
Checks if an item can fit in a chestpack.

### bocr_main_fnc_chestpack
Returns the classname of a unit's chestpack.

### bocr_main_fnc_chestpackContainer
Returns the physical chestpack attached to the unit.

### bocr_main_fnc_chestpackLoadout
Returns the partial [Unit Loadout Array](https://community.bistudio.com/wiki/Unit_Loadout_Array) which stores all items in the unit's chestpack.

### bocr_main_fnc_chestpackVariables
Returns the two-dimensional array used to store variables and values associated with the chestpack.

### bocr_main_fnc_clearAllItemsFromChestpack
Clears all items in a unit's chestpack.

### bocr_main_fnc_itemMass
Returns the item mass of a given item.

### bocr_main_fnc_removeChestpack
Removes and deletes a unit's chestpack.

### bocr_main_fnc_removeItemFromChestpack
Removes an item from a chestpack given it is in the chestpack.

### bocr_main_fnc_removeMagFromChestpack
Removes a magazine from a chestpack with a certain ammo count given it is in the chestpack.