Rough outline of how items work and how to edit / create them:

## General
Custom item names and descriptions can be overridden through the item editor UI. 

To provide a custom icon:
- prepare a .tex file for your icon or icons. This can be a single 160x156 texture or a tile grid of them similar to how the basegame does - example file `natives/stm/gui/ui01/common/item/c00/tex_ui01c00_00_iam.tex.760230703`
- make a copy of any file in `natives/stm/appsystem/gui/prefab/textureholder/npcart/*.pfb.17`
- point the texture file inside it it to your .tex file (most easily edited with [RszTool fork](https://github.com/lingsamuel/RszTool).
- in the item editor, provide the path to your .pfb file and configure the UV placement

## Consumables
1. Use the consumable preset
2. Adjust parameters, conditions regarding when a consumable can/can't be used (full hp, full stamina, ...)
3. Custom script on consume can be provided

## Materials (untested)
Use material preset, configure the parameters

## Armors (tops, pants, mantles, helms)
Each armor item needs to have a corresponding style entry, which then also has one or more prefabs defined.
So:
1. armor catalogs: create the mesh and skin catalog entry for your custom armor (Tops + TopsSkin, Pants + PantsSkin, ...)
2. armor catalogs: enter the paths to your .pfb files
3. style editor: create a style entry and point it to your newly added armor catalog mesh and skin, configure any settings as you deem fit
4. item editor: pick an armor preset of the type of armor you're adding
5. item editor: set your values to whatever you want
6. item editor: copy the ID from your custom style into the StyleNo field on the item (TODO will eventually add a dropdown picker here)

## Weapons
1. Add a weapon entity
2. Copy an existing weapon .pfb file of whatever weapon type you're trying to make (appsystem/equipment/wp/*)
3. Make sure the component app.Weapon -> WeaponID field inside the .pfb matches the ID of the ingame weapon entity, otherwise the game can crash on unpause. Disabling the bundle with the custom weapon and reloading should fix the save (the game removes unknown items automatically).
4. Set the .pfb path in the editor
5. Configure offsets - existing offset settings are displayed below the editor
6. Prepare the item data from the editor and point it to your weapon entity