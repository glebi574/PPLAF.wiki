This wiki should help you to learn how to use PPLAF.
### Main PPLAF features
* Flexible customizable entities creation
* Improved camera controls
* Triggers and switches
### Upcoming features
* Updated particles module
# Getting started
1. Copy `pplaf` folder.
2. Require `pplaf.lua` in the beginning of `level.lua`, other modules will be added automatically.
3. Change values of variables you need in `global_variables.lua`. `START_POS_X` and `START_POS_Y` are used by `camera.lua`. `pplaf.lua` changes level size depending on `LEVEL_WIDTH` and `LEVEL_HEIGTH`.
```
require'/dynamic/pplaf/pplaf.lua'

player.create(START_POS_X, START_POS_Y)

pewpew.add_update_callback(function()
  if GAME_STATE then
    
  end
end)
```