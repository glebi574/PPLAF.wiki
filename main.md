`pplaf` contains several functions and `pplaf` module.  
* [pewpew.print(`...`)](https://github.com/glebi574/PPLAF/wiki/main#nil-pewpewprint)  
* [table.copy(*table* `arr`)](https://github.com/glebi574/PPLAF/wiki/main#table-tablecopy)  
## Functions
### *nil* pewpew.print(`...`)
Redefines `pewpew.print()`, to work same way `print()` does. Now it accepts multiple arguments as input and separates them by tabulation.
```lua
pewpew.print(val1, val2)
```
### *table* table.copy(*table* `arr`)
Copies table by value.
```lua
new_arr = table.copy(arr_proto)
```