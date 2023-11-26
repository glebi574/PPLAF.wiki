`content/weapons.lua` defines `pplaf.weapons` - Weapons framework.
## Overview
`PPLAF` allows you to define entity's ai any way you want. But also `PPLAF` has weapons framework, which allows you to defines weapon types and divide ai functions between entity and its weapons.
### Weapon type
To define `PPLAF` weapon, first we have to create file that returns table with weapon's type. Many things are optional(only ai function is compulsory), so basic PPLAF weapon looks like:  
```lua
return {
  ai = function(weapon) end,
}
```
Now Let's take a look at other `PPLAF` functionality:
```lua
return {
  recharge = 4,
  proto = {recharge = 0},
  constructor = function(weapon) end,
  ai = function(weapon) end,
}
```
> * `recharge` - that's just a variable. You can define any variable in weapon.  
> * *table* `proto` - if presented, proto will be set as metatable of the weapon. So, weapon will have access to any variables in proto.  
> * *function* `constructor` - if presented, it will be called upon weapon creation. `weapon` is weapon that was created.  
> * *function* `ai` - this function must be presented. It's called every tick if entity is alive and not exploding.  

There are other variables, defined upon type load:

> * *str* `file_path` - path of file with weapon type.  
> * *str* `folder_path` - if you use [load_by_typed_dir()](https://github.com/glebi574/PPLAF/wiki/weapons#nil-load_by_typed_dirstr-path-), path to folder containing file with weapon type will be stored.  
### Weapon
We defined `weapon type` and created `entity`, containing `weapon` of this type. Let's see what stored in it:  
> * `recharge` - remember, every variable defined in `proto` will be available in weapon.  
> * `entity` - table with entity, that has this weapon. This allows you access to any parameter of `entity` or `entity type` or this and other `weapons`, etc.  
> * `type` - table with `weapon type`.  
## pplaf.weapons
* [set_type_proto(*str* `path`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-set_type_protostr-path)  
* [load_by_typed_dir(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-load_by_typed_dirstr-path-)  
* [load_by_typed_files(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-load_by_typed_filesstr-path-)  
* [create(*table* entity)](https://github.com/glebi574/PPLAF/wiki/weapons#table-createtable-entity)  
## Variables
`types` - table, containing loaded types with type names as their keys.
## Functions
### *nil* set_type_proto(*str* `path`)
Defines prototype for weapon types by loading it from `path`.
```lua
pplaf.weapons.set_type_proto'/dynamic/assets/weapons/type_proto.lua'
```
### *nil* load_by_typed_dir(*str* `path`, `...`)
Loads weapons from folder. Folder must contain folders, named by names, presented in `...`, and those must contain file with weapon type, named as `weapon.lua`.
```lua
pplaf.weapons.load_by_typed_dir('/dynamic/assets/entities/',
  'triangle_gun',
  'laser'
)
```
### *nil* load_by_typed_files(*str* `path`, `...`)
Loads weapons from folder. Folder must contain files, named as presented in `...`.
```lua
pplaf.weapons.load_by_typed_files('/dynamic/assets/weapons/',
  'triangle_gun',
  'laser'
)
```
### *table* create(*table* entity)
Create all weapons, presented as weapon types in entity type. You don't need to use that function yourself, as PPLAF uses it automatically.