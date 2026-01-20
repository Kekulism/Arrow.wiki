This is the official (incomplete) documentation for ArrowAPI by Vivian Giacobbi and Kekulism.

# What is Arrow?
Arrow is a supplemental modding API originally spun off [Cardsauce](https://balatromods.miraheze.org/wiki/Cardsauce) to provide easy tools for expanding its custom consumable types, Stands and VHS Tapes. It's since expanded to encompass a number of tools for common modding functions and specific new gameplay tools.

Arrow is primarily aimed at developers. Although there are some minor cosmetic and gameplay improvements it can make if you use Arrow in conjunction with other mods, it's best to design around Arrow to make best use of its features

# How to use Arrow
Arrow requires [Lovely (**V0.8.0 or later**)](https://github.com/ethangreen-dev/lovely-injector) and [Steammodded **V1.0.0-beta-1221a or later**](https://github.com/Steamodded/smods). Follow the [SMODS installation guide](https://github.com/Steamodded/smods/wiki) for how to setup and install mods.

Arrow is installed like any other mod by extracting its main directory into the mods directory. You can get the latest release [here](https://github.com/Kekulism/Arrow/releases/tag/v1.1.0).

## Embedded Arrow
Alternatively, if you want to embed Arrow within your own mod to reduce the number of installations, you can install it in a `modules` subfolder according to the below tree:

- Mod Directory
  - Assets
    - ...
  - Localization
    - ...
  - Lovely
    - ...
  - Modules
    - **ArrowAPI**
  - main.lua
  - config.lua

Afterwards, place this code block at the top of your `main.lua` file (or whatever you choose to name your entry point file)
```
local independent_arrow = ArrowAPI
if not independent_arrow then
    SMODS.load_file("modules/Arrow/main.lua")()
end
```

Arrow will take care of any file dependencies and paths if embedded like this, including with its localization. However, you will need to copy its lovely patches into the root directory. This will be addressed come Lovely 0.9.0.