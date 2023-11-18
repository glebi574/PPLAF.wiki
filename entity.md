`content/entity.lua` defines `pplaf.entity` - Entity framework.  
## Overview
To define `PPLAF` entity, first we have to create file that returns table with entity's type. Many things are optional, so basic `PPLAF` entity looks like:
```lua
return {
  group = 'player',
}
```
A lot of things in `PPLAF` are optional(only `group` parameter is compulsory), so lets take a look at other `PPLAF` functionality:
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
> * *str* `group` - defines in which `group` entity will be stored. That's useful, as it allows you to iterate through certain entities, like enemies, players, bullets, etc. `group` has to be defined first by [`add_group()`](https://github.com/glebi574/PPLAF/wiki/entity#nil-add_groupstr-group_name).  
> * *str* `animation` - entity can be animated. You can set this parameter to name of `animation type` and entity will be animated automatically. See how to set up animation types in [animation](https://github.com/glebi574/PPLAF/wiki/animation).  
> * *table* `weapons` - entity can have weapons. You can define this table and insert `weapon type` names.
> * *table* `proto` - if presented, `proto` will be set as `metatable` of the entity. So, entity will have access to any variables in `proto`.  
> * *function* `constructor` - if presented, it will be called upon entity creation. `entity` is entity that was created, `...` are any parameters you've passed to `create` function.  
> * *function* `destructor` - if presented, it will be called upon `destroyA()` call.  
> * *function* `ai` - if presented, this function will be called every tick if entity is alive and not exploding.  

There are other variables, defined upon type load:  

> * *str* `file_path` - path of file with entity type  
> * *str* `folder_path` - if you use [`load_by_typed_dir()`](https://github.com/glebi574/PPLAF/wiki/entity#nil-load_by_typed_dirstr-path-), path to folder containing file with entity type will be stored.  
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
`pewpew_proto` - prototype of `pewpew` functions, that can be used with custom entities. For example: `entity:set_mesh(path, index)`.  
`types` - table, containing loaded types with type names as their keys.  
## Functions
### *nil* add_group(*str* `group_name`)
Creates group.
```lua
pplaf.entity.add_group'player'
```
## *table* get_entities()
Returns `entities` table.
```lua
local entities = pplaf.entity.get_entities()
```
## *table* get_group(*str* `group_name`)
Returns group.
```lua
local players = pplaf.entity.get_group'player'
```
## *table* get_groupL(*str* `group_name`)
Returns list of entities, contained in the `group`.
```lua
local players_list = pplaf.entity.get_groupL'player'
```
## *nil* set_type_proto(*str* `path`)
Defines prototype for entity types by loading it from `path`.
```lua
pplaf.entity.set_type_proto'/dynamic/assets/entities/type_proto.lua'
```
## *nil* load_by_typed_dir(*str* `path`, `...`)
Loads entities from folder. Folder must contain folders, named by names, presented in `...`, and those must contain file with entity type, named as `entity.lua`.
```lua
pplaf.entity.load_by_typed_dir('/dynamic/assets/entities/',
  'rotating_triangle',
  'strange_triangle'
)
```
## *nil* load_by_typed_files(*str* `path`, `...`)
Loads entities from folder. Folder must contain files, named as presented in `...`.
```lua
pplaf.entity.load_by_typed_files('/dynamic/assets/entities/',
  'rotating_triangle',
  'strange_triangle'
)
```
## *table* create(*fx* `x`, *fx* `y`, *str* `type`, `...`)
Creates entity in coordinates (`x`; `y`) of `type` and returns it. `...` arguments are passed to `constructor`, if one was defined.
```lua
local entity = pplaf.entity.create(100fx, 100fx, 'rotating_triangle')
```
## *nil* main()
Maintains entities' AI and destruction.
```lua
pplaf.entity.main()
```