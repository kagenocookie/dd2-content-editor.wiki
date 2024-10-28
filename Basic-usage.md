The basic idea of the mod is that the user downloads a bundle JSON file that contains a list of entities with data that should be modified, places it in the right folder (`GAMEDIR/reframework/data/usercontent/bundles/`), and that's it. 

When first launching (and whenever the game version or content addons change), the game will freeze up for a bit in order to build up a nice friendly cache of all the object types that are used by the mod so don't worry if the game becomes unresponsive the first time or after updates. Last I checked, this takes about 25s on my machine. Subsequent launches should be fast since it's just fetching the cached data.

Once ingame, the main settings are under the content database section. As of now, this includes all loaded bundles load order and a button for making the content editor visible. Load order is only relevant in case multiple bundles modify the same entity - the last, highest numbered bundle's version ends up as the active version. 

![image](https://github.com/user-attachments/assets/78135b14-35cc-4828-baef-051d6132facb)

Some entity changes require a full game restart, most of the time there should be a notification in the UI when such changes are made.

## Editor guide
To make a new mod bundle with the content editor, start off by enabling the editor and going into the User tab and set your name and a default description. This will be saved to all newly created bundles, but can be edited per bundle later. Then, pick a name and create a new bundle from the data bundles tab.

Now check out the other editor tabs and windows and figure out what you want to add or modify.

Types of data that can be modified depends on the prepared editors - someone needs to manually write up a Lua script to fetch the data that is already in the game and how to serialize those to a Lua object. The content editor provides several tools to simplify that process as well as for displaying UI.