`pplaf` contains several functions and `pplaf` module.
## Functions
### *nil* pewpew.print(...)
Redefines `pewpew.print()`, to work same way `print()` does. Now it accepts multiple arguments as input and separates them by tabulation.
```lua
pewpew.print(val1, val2)
```
### *table* table.copy(*table* `arr`)
Copies table by value.
```lua
new_arr = table.copy(arr_proto)
```