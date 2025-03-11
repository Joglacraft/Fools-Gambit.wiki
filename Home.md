Welcome to the Fools-Gambit wiki!

This wiki is mainly intended for **mod developers**. If you are a player looking for information for jokers or aberration cards, check [this wiki](https://balatromods.miraheze.org/wiki/Fool%27s_Gambit) instead.

Currently the mod allows other modders to add their custom original <> alternate cards via several tables and functions.

For all intends and purposes, if you are interacting with any of Fool's Gambit's functions, you'll want to prefix it with `FG`. This is mainly done to prevent clashing with other mods.

### Functions

- `FG.get_equivalent(key,table,passing)`
  - Gets the opposite value of a table.
  - `key`- The entry of the table, be it key or value, that is being passed to the function.
  - `table` - The table the function should compare against.
  - `passing` - Optional. A string being `k` for key or `v`for value, Tells the function if `key` is acting as the key or the value of the table.
  - Example:
  ```lua
  FG.joker_equivalents = {
  j_joker = 'j_fg_joker'
  }
  FG.get_equivalent('j_fg_joker',FG.joker_equivalents,'v')
  -- Key provided is 'j_fg_joker'
  -- Table to look from is 'FG.joker_equivalents'
  -- Key passed is a table's value. Passing is 'v'
  -- Returns j_joker
  ```
- `FG.alternate_card(key,card,table)`
  - Allows to switch any given card to its alternate version. Includes enhancements, editions and seals.
  - `key` - The key of the card that it is being provided. For example: `j_joker`.
  - `card` - The instance of the card that is being alternated.
  - `table` - The table to compare against when alternating. See `FG.joker_equivalents` for more information.
- `FG.alternate_editions(card)`
  - Allows to alternate only the edition of any given card.
  - `card` - The instance of the card that is being alternated.


**IMPORTANT: This page and the mod in general is still work in progress, so expect bugs and changes over time.**