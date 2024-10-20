Events are limited to the 3 types of "random" quests you can find in the wilderness, which is either EnemyBattle (monster culling, where some NPC is being assaulted), NpcGuard (escorting random NPCs) and NpcTravel (affinity escorts for the important NPCs, where they stake out your house when you get home). Events are feature complete for the mod, both modifying existing ones and for creating completely new ones.

Each event consists of a "Data" object and one or more "contexts". The base data defines the start and end position and the starting conditions. The context defines any spawned enemies, is used to vary the available NPCs and define their talk message, as well as defines the type of the event (I'm not sure why type is defined on the context, I don't think there's ever different context types for one data nor would it make sense, Capcom pls).

Example of things that could be done with events:
- add new escort missions for arbitrary NPCs
- add specific enemy spawns to specific locations
- spawn some extra enemies while a certain quest is active
- You can combine any of these in one event, so an escort quest with predefined enemy spawns is possible

The game evaluates every single active event distributed over several frames to check whether it should trigger or not. The base game has very strict limits on the timeframe when these events can occur to give the illusion that they're random, but really if you disable the TimeOfDay conditions they mostly just happen all the time, though each event context has a baked in IntervalTime setting to limit it to once per 30 days (defined on the event context, can be changed).

One thing to keep in mind, only one event can be active at a time. This is a hard limit by how the game code is setup, no easy way to work around that.

## Event enemy spawning logic
- each enemy spawn request set has a list of predefined enemies it can spawn (character id + min/max count + chance), and a total count.
- each enemy spawn row has a group property (A/B/C/D/...). Whenever a spawn is requested, the game picks one group (or does it follow some sort of algorithm?) and evaluates all the rows for that group. Spawn groups can have conditions in the InitSetDatas object.
    - SetCount: determines how many enemies should spawn for this group
    - TimeZoneEnum: likely to limit spawns to a specific timezone (dawn, dusk, ...), though events seem to always allow all timezones
    - SystemFlag: not sure what this does exactly
    - Random: seems to be always 100, I assume it could be the "max int" for the random dice rolls later
- then, it picks random rows to spawn from the chosen group
    - there's 2 ways this could be done, I'm not sure which one the game is using:
        - does a weighted RNG where it adds up all the chances and then picks a number from 0 to sum
        - or it goes through the enemy rows in sequence, doing a dice roll each time to see if it should trigger that spawn
    - each row has a min/max number of enemies it can spawn, where X = min spawned, and Y = max spawned count
    - adds the chosen enemies to the generated set
    - repeat until we've either exhausted all enemy set rows or reached the SetCount limit
- spawn the generated set of enemies
