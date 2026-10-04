Rough outline of how items work and how to edit / create them. Start by reading the whole [basic guide](https://github.com/kagenocookie/dd2-content-editor/wiki/Basic-usage) because there's good knowledge there.

# REE Content Editor
Available [here](https://github.com/kagenocookie/REE-Content-Editor), this is the recommended desktop tool for editing file data for DD2, especially starting with v0.8.0 (if not yet, will be released soon), because it provides a more streamlined experience compared to finding / creating the relevant files directly. Under Windows > Entities, you can find a roughly equivalent view as the ingame content editor, although some things are simpler there. The ingame Content Editor is still required because of some runtime code hooks that need to execute for all features to work - this is achieved by outputting a runtime bundle json that the ingame Content Editor can read and use the same as if it was made directly using it.

For custom items and/or mesh parts, it will auto generate some of the necessary .pfb files, auto-assign the IDs, as well as show an immediate preview of your items where possible.

# Editing armors
- [Set up a bundle](https://github.com/kagenocookie/dd2-content-editor/wiki/Basic-usage#editor-guide)
- Open up the Items > Styles > [type of item]Style tab
- Find the item / style you wish to edit
- Select the variant you wish to edit (the settings are separate for male and female, if you wish to change both then do one and then repeat with the other)
- Depending on the item type, there's going to be a lot or a little less fields here
- Don't be afraid of just clicking stuff and seeing what happens, it's not going to break your game or anything
- Edit whichever fields you want to edit
- Move into active bundle
- Save

## Hiding armor parts
- `<something>HideParts` fields represent the parts of the mesh that are displayed when an item is using this style
- The actual part that gets toggled completely depends on the item and they're not consistent so just try which checkbox does what

## Swapping armor parts
- `MeshID` / `SkinID` fields are used to select the mesh and material
- Open up a second style window (find Styles from the `<open new window>` at the top of the main editor)
- Find the style you wish to change INTO
- Back in the main window, change the corresponding mesh and skin ID to the one you found in the second window
- Press "Force swap meshes" to make the change apply in real time if you have the item equipped

## Make an NPC outfit wearable
- Open a new "NPC appearance" window
- Open up the costume data section
- If you wish to apply the whole outfit style as-is, find the item (items>Item data) you wish to change and set its StyleNo to that one
- If you wish to only apply a part of it (assuming it has any toggleable parts), open up a new style window and find it there, then follow the [Swapping armor parts] section
- If you wish to make the outfit an independent custom item instead of replacing an existing one, follow the instructions in the custom items section for preparing an Icon, and set its StyleNo to the style you found on the NPC

# Adding custom items

## General
Custom item names and descriptions can be overridden through the item editor UI. 

To provide a custom icon:
- prepare a .tex file for your icon or icons. This can be a single 156x156 texture or a tile grid of them similar to how the basegame does - example file `natives/stm/gui/ui01/common/item/c00/tex_ui01c00_00_iam.tex.760230703`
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
1. Create armor prefabs for each armor part mesh you have (copy any existing armor prefab from `appsystem\charaedit\ch000\parts\tops\bd\mesh`)
2. Set the Mesh and resource paths inside the pfb to your actual meshes
3. Armor catalogs: create the mesh and skin catalog entry for your custom armor (Tops + TopsSkin, Pants + PantsSkin, ...)
4. Armor catalogs: enter the paths to your .pfb files
5. Styles: create a style entry and point it to your newly added armor catalog mesh and skin, configure any settings as you deem fit
6. Item data: pick an armor preset of the type of armor you're adding
7. Item data: select your custom style for the StyleNo field on the item
8. Item data: set the other parameters to whatever you want

## Weapons
I recommend using [REECE](https://github.com/kagenocookie/REE-Content-Editor) for file editing, to make things less error prone compared to other tools.

1. Weapons catalogs: Add a weapon entity and note down the ID
2. Pfb: Copy an existing weapon .pfb file of whatever similar weapon as the type you're trying to make (appsystem/equipment/wp/*). **Make sure you're using the latest files, otherwise it won't load** - the recommended tools should handle that automatically for you.
3. Pfb: Make sure the component app.Weapon -> ID field matches the ID of the ingame weapon entity, otherwise the game can crash on unpause and just not work correctly in general. If you're adding a custom .mesh / .mdf2, you need to also modify the filepaths inside the via.render.Mesh component.
4. Weapon catalogs: Set the .pfb path in the editor
5. Weapon catalogs: Configure offsets - existing offset settings are displayed below the editor
6. Item data: Prepare the item data from the editor and point it to your weapon entity

If you get any sort of crashing, disabling the bundle with the custom weapon and reloading should fix the save (the game removes unknown items automatically).

### Prefab editing short guide
For standalone weapons you need to make sure you're using custom paths for the mdf2 and textures, otherwise it'll conflict with the vanilla weapons. That's the whole point of non-replacer weapons and you can't go around having to modify those. All file paths need to be a relative path like `mymodname/myweapon.pfb` or wherever you wanna put them, not your actual disk file paths like C:/whatever and without any natives/stm prefix in it and no version at the end.

Creating a bundle in REE CE (>= v0.8.0) and starting from there will simplify some things in regards to file handling as well as letting you get a preview of the final result, but here's the basic list of required steps. 

1. find a base weapon of the weapon type and similar in appearance to your own one
2. press the "Duplicate" button which will automatically create a copy of the .pfb file
3. click the eye button to show the .pfb file preview, then on the first object in the list and expand the via.render.Mesh component
4. take that .mdf2 file, save it as a new file next to your pfb or wherever and point the Mesh component to your new file
5. put your custom .mesh file into the mesh field as well
6. open the mdf2 and update the .tex paths to your custom ones and duplicate the materials as needed by your mesh

Now you can apply patches via the menu and go ingame and it should just work. Once you're done and confirmed everything working the way you want it to, you can publish the bundle and zip that up for a release.
