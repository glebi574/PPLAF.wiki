This wiki should help you to learn how to use PPLAF.
### Main PPLAF features
* Flexible customizable entities creation
* Improved camera controls
* Triggers and switches
### Upcoming features
* Updated particles module
# Getting started
1. Copy `pplaf` folder.
2. Require `pplaf.lua` and call `pplaf.init(path)`, where `path` is path of PPLAF folder. It will load all modules.
3. Change values of variables in `pplaf/global_variables.lua` and settings in `pplaf/settings.lua` if necessary. `START_POS_X` and `START_POS_Y` are used by `camera.lua`. `pplaf.init()` changes level size depending on `LEVEL_WIDTH` and `LEVEL_HEIGTH`.
```
require'/dynamic/pplaf/pplaf.lua'
pplaf.init'/dynamic/pplaf/'

player.create(START_POS_X, START_POS_Y)

pewpew.add_update_callback(function()
  if GAME_STATE then
    pplaf.main()

  end
end)
```