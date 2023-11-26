`content/animation` defines `pplaf.animation` - Animation framework.
## Overview
`pewpew` has basic features, that allow you to create 30/60fps animations. `PPLAF` automates this process and adds a lot of flexible features.
### Animation type
To define `PPLAF` animation, first we have to create file that returns table with animation's type. Some things are optional. If they won't be presented, they will be automatically set to certain values that shouldn't affect your animation if everything else is correct. Basic `PPLAF` animation looks like:
```lua
local frame_amount = 90
return {
  template = 0,
  frames_per_tick = 2,
  frame_offset = 0,
  variation_amount = 10,
  frame_amount = frame_amount,
  path = '/dynamic/pplaf/assets/meshes/flamethrower.lua',
  actions = {
    {'wait', frame_amount},
  },
}
```
> * `template` - index, which defines how animation is stored and will be processed.
> * `frames_per_tick` - if `1`, every tick, mesh `A` is applied to entity, 30fps animation. If `2`, every tick, meshes `A` and `A + 1` are applied to entity, 60fps animation. See *.
> * `frame_offset` - additional offset, which allows you to store additional frames after ones, used in animation. If isn't presented, it is automatically set to 0. See *.
> * `variation_amount` - amount of variations, animation has. If not presented, it is automatically set to 1. See *.
> * `frame_amount` - amount of frames one animation's variation has. See *.
> * `path` - path to file, containing animation or folder, containing animation files, named from `1.lua` to `N.lua`. See *.
> * `actions` - table, containing actions, tables with parameters, that tell `PPLAF`, how it should animate entity in that moment.  

The best practice would be defining `animation type`, loading it and requiring it by mesh/animation/animation generator. This way you can change parameters once and they will be changed both in animation settings and in mesh itself.
## Animation
We defined `animation type` and created entity, containing corresponding `animation`. Let's see, what stored in this `animation`:
> * `type` - table, containing `animation type`.
> * `frame` - current frame. Frame is incremented depending on `frames_per_tick` and `frame_offset`.
> * `action` - index of current action.
> * `action_param` - table, containing copy of current action from `animation.type.actions`. Parameters in this table will be changed over time, they're used to process action.
> * `variation_index` - index of variation[0; N - 1], that will be used by this animation. It is set randomly, but can also be overridden if entity's `constructor` or `proto` defines `entity.override_animation_variation` with certain index of variation.
> * `variation_offset` - automatically calculated, depending on `frames_per_tick` and `frame_offset`. It is used to calculate current frame. See *.  
## Template
`animation.templates` contains templates, which define how animation is stored and will be processed:
> * `sf` = 0 - animation is stored in single file, `A` variations are stored in this file, every variation contains `B` frames.
> * `mf_variation` = 1 - animation is stored in multiple files, every file represents 1 variation of animation and contains `B` frames.
> * `mf_frame` = 2 - aniamtion is stored in multiple files, every file represents 1 frame of animation and contains `A` variations.
> * `mf_variated_frame` = 3 - animation is stored in multiple files, every file represents 1 variation of 1 frame.
## pplaf.animation
* [load_by_typed_dir(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/animation#nil-load_by_typed_dirstr-path-)  
* [load_by_typed_files(*str* `path`, `...`)](https://github.com/glebi574/PPLAF/wiki/animation#nil-load_by_typed_filesstr-path-)  
* [preload_all()](https://github.com/glebi574/PPLAF/wiki/animation#nil-preload_all)  
## Variables
`types` - table, containing loaded types with type names as their keys.
`template` - table, containing indexes, which determine how animation is stored and will be processed.
`actions` - table, containing indexes, which determine how animation will be processed while certain action is active.
## Functions
### *nil* load_by_typed_dir(*str* `path`, `...`)
Loads animations from folder. Folder must contain folders, named by names, presented in `...`, and those must contain file with animation type, named as `animation.lua`.
```lua
pplaf.animation.load_by_typed_dir('/dynamic/assets/entities/',
  'rotating_triangle',
  'strange_triangle'
)
```
### *nil* load_by_typed_files(*str* `path`, `...`)
Loads animations from folder. Folder must contain files, named as presented in `...`.
```lua
pplaf.animation.load_by_typed_files('/dynamic/assets/animations/',
  'rotating_triangle',
  'strange_triangle'
)
```
### *nil* preload_all()
Loads all animations to avoid lag and/or delay while accessing mesh for the first time.
```lua
pplaf.animation.preload_all()
```