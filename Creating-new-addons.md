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