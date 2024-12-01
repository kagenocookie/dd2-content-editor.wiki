Rough outline of how items work and how to edit / create them:

## General
Custom item names and descriptions can be overridden through the item editor UI. 

To provide a custom icon:
- prepare a .tex file for your icon or icons. This can be a single 160x156 texture or a tile grid of them similar to how the basegame does - example file `natives/stm/gui/ui01/common/item/c00/tex_ui01c00_00_iam.tex.760230703`
- in the item editor, provide the path to your .tex file and configure the UV placement

## Consumables
1. Use the consumable preset
2. Adjust parameters, conditions regarding when a consumable can/can't be used (full hp, full stamina, ...)
3. Custom script on consume can be provided

## Materials (untested)
Use material preset, configure the parameters

## Armors (tops, pants, mantles, helms)
Each armor item needs to have a corresponding style entry, which then also has one or more armor catalog prefabs defined.
So:
1. Armor catalogs: create the mesh and skin catalog entry for your custom armor (Tops + TopsSkin, Pants + PantsSkin, ...)
2. Armor catalogs: enter the paths to your .pfb files
3. Styles: create a style entry and point it to your newly added armor catalog mesh and skin, configure any settings as you deem fit
4. Item data: pick an armor preset of the type of armor you're adding
5. Item data: select your custom style for the StyleNo field on the item
6. Item data: set the other parameters to whatever you want

## Weapons
1. Weapons catalogs: Add a weapon entity and note down the ID
2. Pfb: Copy an existing weapon .pfb file of whatever similar weapon as the type you're trying to make (appsystem/equipment/wp/*)
3. Pfb: Need to modify the .mesh and .mdf2 filepaths in via.render.Mesh, as well as in the InstanceInfo array (recommend using [010 editor](https://github.com/alphazolam/RE_RSZ) here, RszTool doesn't let you edit the instance infos). Also make sure the component app.Weapon -> ID field matches the ID of the ingame weapon entity, otherwise the game can crash on unpause and just not work correctly in general. 
4. Weapon catalogs: Set the .pfb path in the editor
5. Weapon catalogs: Configure offsets - existing offset settings are displayed below the editor
6. Item data: Prepare the item data from the editor and point it to your weapon entity

If you get any sort of crashing, disabling the bundle with the custom weapon and reloading should fix the save (the game removes unknown items automatically).