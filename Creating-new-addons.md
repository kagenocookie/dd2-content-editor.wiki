The content editor expects a specific flow for optimal behavior for addons. The gist of it is:
- addon defines its entity types (`udb.register_entity_type('entity_type')`)
- the content editor waits for game data to be properly setup (in the rare case of super early REF startup)
- the content editor triggers the get_existing_data event, at this point every addon that is listening to this event should fetch any existing data from the game catalogs etc (`udb.events.on('get_existing_data', function () end)`)
- after that, all activated bundles are loaded in the user defined order
- the importer function is called for each imported entity, given both the import data and the existing instance as a parameter (so there's no need to keep separate track of objects)
- the importer function should then either update or create a new runtime entity instance, and ensure all the data is in the right place for the game to use it
    - for entities where adding data to the game one by one might be expensive, there's also a `data_imported` event TODO describe
