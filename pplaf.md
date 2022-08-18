`pplaf` contains several functions and `pplaf` module. This file automatically requires every PPLAF module.
## Functions
### *bool* chance(*int* `var`)
Returns true or false with chance determined by `var`.
```
local x = chance(60)
```
### *id* new_string(*FixedPoint* `x`, *FixedPoint* `y`, *String* `str`)
Creates entity and sets string to it, returns it's id.
```
local text_id = new_string(1000fx, 1000fx, 'Hello World!')
```
### *bool* is_alive(*id* `id`)
Checks if entity is alive and not being destroyed.
```
if is_alive(id) then
  print(id)
end
```
### *void* stop_game()
Stops game and switches `GAME_STATE`.
### *table* table.copy(*table* `arr`)
Copies table by value.