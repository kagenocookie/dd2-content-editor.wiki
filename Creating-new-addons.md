The content editor expects a specific flow for optimal behavior for addons. The gist of it is:
- an addon registers its entity types (`udb.register_entity_type('entity_type')`)
- the content editor waits for at least one frame to ensure all installed addons managed to execute, and then for some of the game data to be properly setup (in the rare case of super early REF startup)
- the content editor emits the 'get_existing_data' event, at this point every addon that is listening to this event should fetch any existing data from the game catalogs etc
- after that, all activated bundles are loaded in the user defined order
- the importer function is called for each imported entity, given both the import data and the existing instance as a parameter (so there's no need to keep separate track of objects)
- the importer function should then either update or create a new runtime entity instance, and ensure all the data is in the right place for the game to use it
    - for entities where adding data to the game one by one might be expensive, there's also a `data_imported` event so the imported entities can be bulk inserted into the game
    - the payload of the event contains an object like {[entity_type] = {entity1, entity2}}, with a separate array for each unique type of entity that was imported in this batch
    - during a full bundle load, the event is triggered only for entities whose instance changed during the bundle import, meaning either a new entity that is not yet present in the game data, or a new entity instance was created/replaced. It is also triggered for any single load or reimport of an entity.
    - example: https://github.com/kagenocookie/dd2-content-editor/blob/master/reframework/autorun/quest_editor/database.lua#L550

Simple addon example (retrieval of existing data, defining a new entity type, basic editor window and tab, a few UI display field overrides): https://github.com/kagenocookie/dd2-content-editor/blob/0dfc82668e4d2848bbdff3370e62842bdb247cf5/reframework/autorun/editor_shops.lua

## Snippets
Extend the content database with a new entity type
```lua
local udb = require('content_editor.database')
udb.register_entity_type('event_context', {
    import = function (data, instance)
        --- @cast instance EventContext|nil
        local instance = instance or {}
        instance.data = import_handlers.import('app.SuddenQuestSelectData', data.data, instance.data)
        sdk.get_managed_singleton('app.SomeManager').MyDataList[instance.id] = instance.data
        return instance
    end,
    export = function (entity)
      return {
        data = import_handlers.export(entity.data, 'app.SuddenQuestSelectData')
      }
    end,
    delete = delete_event_context,
    root_types = {'app.SuddenQuestSelectData'},
    insert_id_range = {100000, 999000},
})
```

Add a new editor window and tab:
```lua
local udb = require('content_editor.database')
local editor = require('content_editor.editor')
local ui = require('content_editor.ui') -- this import provides some common editor features to simplify editor code

editor.define_window('my_custom_editor', 'Nice title', function (state)
  -- write any imgui code you want here
  imgui.text('Hello, world!')

  -- simple way to offer customizable presets when creating new entities, presets are located in reframework/data/usercontent/presets/object_type/`
  if editor.active_bundle then
    local create, preset = ui.editor.create_button_with_preset(state, 'object_type', 'new_ctx', 'New event')
    if create then
      -- create a new entity with some initial values, can be taken from a preset or defined manually
      local newEntity = udb.insert_new_entity('object_type', editor.active_bundle, preset or {})
      ui.editor.set_selected_entity_picker_entity(state, 'object_type', newEntity)
    end
  end

  -- easy-to-use entity picker
  local selectedEntity = ui.editor.entity_picker('quest', state)

  -- do something to display the entity here
  if selectedEntity then
    imgui.text('ID: ' .. selectedEntity.id)
  end
end)

editor.add_tab('my_custom_editor')
```
