`content/weapons.lua` defines `pplaf.weapons` - Weapons framework.

## pplaf.weapons
* [set_type_proto(*str* `path`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-set_type_protostr-path)  
* [load_by_typed_dir(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-load_by_typed_dirstr-path-)  
* [load_by_typed_files(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/weapons#nil-load_by_typed_filesstr-path-)  
* [create(*table* entity)](https://github.com/glebi574/PPLAF/wiki/weapons#table-createtable-entity)  
## Variables
`types` - table, containing loaded types with type names as their keys.
## Functions
## *nil* set_type_proto(*str* `path`)
Defines prototype for weapon types by loading it from `path`.
```lua
pplaf.weapons.set_type_proto'/dynamic/assets/weapons/type_proto.lua'
```
## *nil* load_by_typed_dir(*str* `path`, `...`)
Loads weapons from folder. Folder must contain folders, named by names, presented in `...`, and those must contain file with weapon type, named as `weapon.lua`.
```lua
pplaf.weapons.load_by_typed_dir('/dynamic/assets/weapons/',
  'triangle_gun',
  'laser'
)
```
## *nil* load_by_typed_files(*str* `path`, `...`)
Loads weapons from folder. Folder must contain files, named as presented in `...`.
```lua
pplaf.weapons.load_by_typed_files('/dynamic/assets/weapons/',
  'triangle_gun',
  'laser'
)
```
## *table* create(*table* entity)
Create all weapons, presented as weapon types in entity type. You don't need to use that function yourself, as PPLAF uses it automatically.