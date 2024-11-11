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
- each enemy spawn row has a group property (A/B/C/D/...). Whenever a spawn is requested, the game groups up these spawn sets based on their RandomStart and RandomEnd flag, one for each of these groups, and evaluates all the rows for that group. Spawn groups can have additional conditions in the InitSetDatas object.
    - SetCount: determines how many enemies should spawn for this group
    - TimeZoneEnum: likely to limit spawns to a specific timezone (dawn, dusk, ...), though events seem to always allow all timezones
    - SystemFlag: used to group up spawn sets
    - Random: seems to be always 100, I assume it could be the "max int" for the random dice rolls later
- then, it picks random rows to spawn from the chosen group
    - there's 2 ways this could be done, I'm not sure which one the game is using:
        - does a weighted RNG where it adds up all the chances and then picks a number from 0 to sum
        - or it goes through the enemy rows in sequence, doing a dice roll each time to see if it should trigger that spawn
    - each row has a min/max number of enemies it can spawn, where X = min spawned, and Y = max spawned count
    - adds the chosen enemies to the generated set
    - repeat until we've either exhausted all enemy set rows or reached the SetCount limit
    - the algorithm uses the AutoSetGuid to ensure the same row doesn't get spawned twice - these need to be unique
- spawn the generated set of enemies

## Execution logic
- The app.SuddenQuestManager checks all available sudden quest entities distributed one-ish per frame, calls their update() method.
- If a sudden quest is already active, a second one can't start
- app.SuddenQuestEntity update method checks all ContextDataList items and adds all that are "executable" to the _ExecutableList field
- app.SuddenQuestEntity:checkStartCondition() is then called and the event activates as soon as this returns true

Relevant sources (I won't be actively keeping these up to date, they may no longer be fully correct at some point if they update this):
```cs
public class SuddenQuestEntity
{
    public bool checkStartCondition()
    {
        if (_CurrentPhase != app.SuddenQuestEntity.Phase.Standby) return false; // Standby = 0
        if (_ExecutableList.Count == 0) return false;

        app.AIWorldGraphNode? startLocation = app.AIAreaManager.Instance.getKeyLocationNode(StartLocation);
        if (startLocation == null) return false;

        app.Character? character = app.CharacterManager.ManualPlayer;
        if (character == null || !character.Active) return false;
        via.Transform transform = character.Transform;

        var xDistance = startLocation.Pos.x - transform.Position.x;
        var yDistance = startLocation.Pos.y - transform.Position.y;
        var distanceSqr = xDistance * xDistance + yDistance * yDistance;
        if (StartDistanceMin * StartDistanceMin > distanceSqr || StartDistanceMax * StartDistanceMax < distanceSqr) {
            return false;
        }

        if (character.IsStandOnCharacter || character.IsClimbOnCharacter) {
            // I'm not fully sure what's going on in here, rough approximation
            var something = qword_14FD46508;
            var climbCtrl = character.ClimbCtrl;
            Action<AISituationAdditionalCondition> action = (action fetched / constructed from somewhere, probably some autogenerated lambda);
            if (climbCtrl._Mode != 0 && climbCtrl.TargetRootObject != null && climbCtrl.TargetRootObject.Enabled && action != null) {
                action.Invoke();
            }

            if (something[0x10] == 0) return false;
        }

        if (BattleManager._BattleMode == Battle) {
            return false;
        }

        // check interval cooldown time
        if (_LastHour != -1 && _LastDay != -1 && TimeManager._TimeData.InGameHour + 24 * (TimeManager_TimeData.InGameDay - _LastDay) - _LastHour < IntervalHour) {
            return false;
        }

        return StartCondition.evaluate();
    }
}

public class SuddenQuestCondition
{
    public bool evaluate()
    {
        if (_ConditionArray.Count == 0) return true;

        foreach (var cond in _ConditionArray) {
            if (cond.evaluate()) {
                if (_Operator == Or) {
                    return true;
                }
            } else if (_Operator == And) {
                return false;
            }
        }
        return _Operator != Or;
    }
}
```

Almost 1:1 Lua snippet for the checkStartCondition method
```lua
local this = sdk.get_managed_singleton('app.SuddenQuestManager')._EntityDict[114700]
if not this then print('entity not found') end

if this._CurrentPhase ~= 0 then print('phase not 0') end
if this._ExecutableList:get_Count() == 0 then print('list empty') end

local loc = sdk.get_managed_singleton('app.AIAreaManager'):getKeyLocationNode(this:get_StartLocation())
if loc == nil then print('loc is nul') end

local player = sdk.get_managed_singleton('app.CharacterManager'):get_ManualPlayer()
if not player then print ('no player') end
local transform = player:get_Transform()
local xdist = loc:get_Pos().x - transform:get_UniversalPosition().x
local ydist = loc:get_Pos().y - transform:get_UniversalPosition().y
local distanceSqr = xdist * xdist + ydist * ydist;
if this:get_StartDistanceMin() * this:get_StartDistanceMin() > distanceSqr or this:get_StartDistanceMax() * this:get_StartDistanceMax() < distanceSqr then
    print('distance issue')
end

if player:get_IsStandOnCharacter() or player:get_IsClimbOnCharacter() then
    print('cease your acrobatics, Arisen')
end

local BattleManager = sdk.get_managed_singleton('app.BattleManager')
if BattleManager._BattleMode == 2 then print('in battle') end

local TimeManager = sdk.get_managed_singleton('app.TimeManager')
if this._LastHour ~= -1 and this._LastDay ~= -1 and
    (TimeManager._TimeData:get_InGameHour() + 24 * (TimeManager._TimeData:get_InGameDay() - this._LastDay) - this._LastHour < this.IntervalHour)
    then
    print('time limit')
end
print('end')
```