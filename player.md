`content/player.lua` defines `pplaf.player` - `entity` framework addon.  
## Overview
`player` is addon for `entity` framework, that allows you to create `player` ships. You use this framework only to create `player` ships and fix function prototypes, everything else still need to be done using `entity` framework. If you want to use custom player ships, just use `entity` framework.
## pplaf.player
* [reassign_prototypes(`...`)](https://github.com/glebi574/PPLAF/wiki/player#nil-reassign_prototypes)  
* [create(*fx* `x`, *fx* `y`, *str* `type`, `...`)](https://github.com/glebi574/PPLAF/wiki/player#table-createfx-x-fx-y-str-type-)  
## Variables
`pewpew_proto` - prototype of `pewpew` functions, that can be used with player entities. For example: player:get_position(). See [pewpew_proto_player.lua](https://github.com/glebi574/PPLAF/blob/main/pplaf/content/pewpew_proto_player.lua) for more function prototypes.  
## Functions
### *nil* reassign_prototypes(`...`)
You create players using `entity type`, but `player` entity isn't `custom` entity and their functions aren't always compatible, so you have to manually call this function and it will change `pewpew_proto` to correct one. `...` are names of `entity` types, that have to be reassigned. Also this means that `proto`, defined in `type_proto` won't be assigned to entity's `proto` and will be replaced by `pewpew_proto`. You can ignore incorrect `pewpew_proto` being assigned and just use `pewpew` functions or only function prototypes, compatible with both `custom` and `player` entities.  
```lua
pplaf.player.reassign_prototypes('player')
```
### *table* create(*fx* `x`, *fx* `y`, *str* `type`, `...`)
Basically it's same as `pplaf.entity.create`, just with few changes.  
```lua
pplaf.player.create(100fx, 100fx, 'player')
```