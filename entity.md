`content/entity.lua` defines `pplaf.entity` - Entity framework.  
Examples: [assets/entities/](https://github.com/glebi574/PPLAF/tree/main/pplaf/assets/entities)
## Overview
### Entity type
To define `PPLAF` entity, first we have to create file that returns table with entity's type. Many things are optional(only `group` parameter is compulsory), so basic `PPLAF` entity looks like:
```lua
return {
  group = 'player',
}
```
Now lets take a look at other `PPLAF` functionality:
```lua
local hp = 10
return {
  hp = hp
  group = 'player',
  animation = 'rotating_triangle',
  weapons = {'basic_gun'},
  proto = {hp = hp},
  constructor = function(entity, ...) end,
  destructor = function(entity, ...) end,
  ai = function(entity) end,
}
```
> * `hp` - that's just a variable. You can define any variable in entity.
> * `group` - defines in which `group` entity will be stored. That's useful, as it allows you to iterate through certain entities, like enemies, players, bullets, etc. `group` has to be defined first by [`add_group()`](https://github.com/glebi574/PPLAF/wiki/entity#nil-add_groupstr-group_name).  
> * `animation` - entity can be animated. You can set this parameter to name of `animation type` and entity will be animated automatically. See how to set up animation types in [animation](https://github.com/glebi574/PPLAF/wiki/animation).  
> * `weapons` - entity can have weapons. You can define this table and insert `weapon type` names. See how to set up weapon types in [weapons](https://github.com/glebi574/PPLAF/wiki/weapons).
> * `proto` - if presented, `proto` will be set as `metatable` of the entity. So, entity will have access to any variables in `proto`.  
> * `constructor` - if presented, it will be called upon entity creation. `entity` is entity that was created, `...` are any parameters you've passed to `create` function.  
> * `destructor` - if presented, it will be called upon `destroyA()` call.  
> * `ai` - if presented, this function will be called every tick if entity is alive and not exploding.  

There are other variables, defined upon type load:  

> * `file_path` - path of file with entity type.  
> * `folder_path` - if you use [`load_by_typed_dir()`](https://github.com/glebi574/PPLAF/wiki/entity#nil-load_by_typed_dirstr-path-), path to folder containing file with entity type will be stored.  

We defined everything, that PPLAF can process, so let's take a look at entity maintenance.  

* `create()` - this function creates entity, assigns `proto` to it, defines several function depending on what is stored in entity's type and calls constructor if one was defined.  
* `ai()` - while entity is alive and not exploding, `ai` function is called, if it was defined. AI and entity destruction are maintained by `main()` function. If entity was destroyed, it won't be processed. It's somewhat hard to manually define if destroyed entity was already processed, or not, because of how entities are stored and processed by PPLAF, so be careful.  
* `destruction` - this part might be a bit confusing. PPLAF defines `entity:destroy()` as prototype of `pewpew.entity_destroy(id)`. Also PPLAF defines  `entity:destroyA(...)`, which calls destructor and removes entity from PPLAF. PPLAF doesn't destroy entities, it only removes them from corresponding storage. You have to call `destroyA()`, otherwise entity will be kept in `PPLAF` storage. This won't show you any errors, but over time this can cause performance issues and maybe even OOM.  
`entity type` was created, it's time to load it for further use:
```lua
pplaf.entity.load_by_typed_files('/dynamic/assets/entities/',
  'strange_triangle'
)
```
### Entity
We defined `entity type` and created entity. Let's see, what stored in it:
> * `hp` - remember, every variable defined in `proto` will be available in `entity`.  
> * `id` - entity's id.
> * `type` - table with `entity type`.
> * `weapons` - table with `weapon` tables if they were defined in `entity type`.
> * `animation` - table with information, required for `animation` framework to work, if `animation` was defined in `entity type`.
> * `is_alive` - value, representing if entity is alive or not. This value is used to know if `ai()` should be called or not and set automatically by `entity:destroy()` and `entity:start_exploding()`.
> * `is_exploding` - value, representing if entity is exploding or not. This value is used to know if `ai()` should be called or not and set automatically by `entity:start_exploding()`.
> * `__indexP` - internal value, used for entity destruction. Don't modify if you don't know what you're doing.
> * `functions` - `pewpew` functions are assigned to entity with slightly changed names. Usually these changes remove `customizable_entity_` or `entity_`. You can also assigned any function or value in `proto` or manually in `constructor`.  

To create loaded entity you call `create()`:
```lua
pplaf.entity.create(100fx, 100fx, 'strange_triangle')
```
## pplaf.entity
* [add_group(*str* `group_name`)](https://github.com/glebi574/PPLAF/wiki/entity#nil-add_groupstr-group_name)  
* [get_entities()](https://github.com/glebi574/PPLAF/wiki/entity#table-get_entities)  
* [get_group(*str* `group_name`)](https://github.com/glebi574/PPLAF/wiki/entity#table-get_groupstr-group_name)  
* [get_groupL(*str* `group_name`)](https://github.com/glebi574/PPLAF/wiki/entity#table-get_grouplstr-group_name)  
* [set_type_proto(*str* `path`)](https://github.com/glebi574/PPLAF/wiki/entity#nil-set_type_protostr-path)  
* [load_by_typed_dir(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/entity#nil-load_by_typed_dirstr-path-)  
* [load_by_typed_files(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/entity#nil-load_by_typed_filesstr-path-)  
* [create(*fx* `x`, *fx* `y`, *str* `type`, `...`)](https://github.com/glebi574/PPLAF/wiki/entity#table-createfx-x-fx-y-str-type-)  
* [main()](https://github.com/glebi574/PPLAF/wiki/entity#nil-main)  
## Variables
`pewpew_proto` - prototype of `pewpew` functions, that can be used with custom entities. For example: `entity:set_mesh(path, index)`. See [pewpew_proto.lua](https://github.com/glebi574/PPLAF/blob/main/pplaf/content/pewpew_proto.lua) for more function prototypes.  
`types` - table, containing loaded types with type names as their keys.  
## Functions
### *nil* add_group(*str* `group_name`)
Creates group.
```lua
pplaf.entity.add_group'player'
```
### *table* get_entities()
Returns `entities` table.
```lua
local entities = pplaf.entity.get_entities()
```
### *table* get_group(*str* `group_name`)
Returns group.
```lua
local players = pplaf.entity.get_group'player'
```
### *table* get_groupL(*str* `group_name`)
Returns list of entities, contained in the `group`.
```lua
local players_list = pplaf.entity.get_groupL'player'
```
### *nil* set_type_proto(*str* `path`)
Defines prototype for entity types by loading it from `path`.
```lua
pplaf.entity.set_type_proto'/dynamic/assets/entities/type_proto.lua'
```
### *nil* load_by_typed_dir(*str* `path`, `...`)
Loads entities from folder. Folder must contain folders, named by names, presented in `...`, and those must contain file with entity type, named as `entity.lua`.
```lua
pplaf.entity.load_by_typed_dir('/dynamic/assets/entities/',
  'rotating_triangle',
  'strange_triangle'
)
```
### *nil* load_by_typed_files(*str* `path`, `...`)
Loads entities from folder. Folder must contain files, named as presented in `...`.
```lua
pplaf.entity.load_by_typed_files('/dynamic/assets/entities/',
  'rotating_triangle',
  'strange_triangle'
)
```
### *table* create(*fx* `x`, *fx* `y`, *str* `type`, `...`)
Creates entity in coordinates (`x`; `y`) of `type` and returns it. `...` arguments are passed to `constructor`, if one was defined.
```lua
local entity = pplaf.entity.create(100fx, 100fx, 'rotating_triangle')
```
### *nil* main()
Maintains entities' AI and destruction.
```lua
pplaf.entity.main()
```