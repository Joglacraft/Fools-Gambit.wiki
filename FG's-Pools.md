Fool's Gambit utilizes some custom pools to make some objects work. All of them are housed inside `FG.POOLS`.

Inside every pool there should always be a `_calculate` function, which should dictate how the pool should be emptied and re-filled.


## Available pools
Currently the pools added by Fool's Gambit are:
- `base_enhancement` - (array of object keys) Enhancements that are eligible to be selected when selecting a random enhancement. Example usages include Tarot cards and Jokers.\
Vanilla enhancements are included by default, while modded enhancements aren't. To mark an enhancement as eligible, simply add its key to the pool or set `fg_data.base_enhancement` to true.

  ```lua
  -- Your object
  config = {
    fg_data = {
      -- Other FG data
      base_enhancement = true
    }
  }
  ```

## Utility functions

- `FG.FUNCS.recalculate_pool(pool)` - Shortcut function to execute `FG.POOLS[pool]._calculate`.
- `FG.FUNCS.recalculate_pools()` - Shortcut function to execute `FG.POOLS[pool]._calculate` in all pools.  