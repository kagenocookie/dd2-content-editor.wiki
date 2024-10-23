Rough outline of how items work and how to edit / create them:

## TODO
- Item icons
- Names

## Consumables
1. Use the consumable preset
2. Adjust parameters, conditions regarding when a consumable can/can't be used (full hp, full stamina, ...)
3. Custom script on consume can be provided

## Materials (untested)
Use material preset, configure the parameters

## Armors (tops, pants, mantles, helms)
Each armor item needs to have a corresponding style entry, which then also has one or more prefabs defined.
So:
1. armor catalogs: Create the mesh and skin catalog entry for your custom armor (Tops + TopsSkin, Pants + PantsSkin, ...)
2. armor catalogs: (at the moment) save your bundle and manually edit the paths in the JSON (end goal:) enter the paths to your pfb files
3. style editor: (TODO: add new style button to UI) find an existing style entry, add it to your bundle, save, manually edit the bundle JSON to a new unused ID
4. style editor: create a style entry and point it to your newly added armor catalog mesh and skin
5. item editor: pick an armor preset of the type of armor you're adding
6. item editor: set your values to whatever you want
7. item editor: copy the ID from your custom style into the StyleNo field on the item (TODO will eventually add a dropdown picker here)

## Weapons
TODO
