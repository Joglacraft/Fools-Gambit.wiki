For all intends and purposes, if you are interacting with any of Fool's Gambit's functions, you'll want to prefix it with `FG`. This is mainly done to prevent clashing with other mods.

**IMPORTANT: All these functions are subject to change in the future, as Fool's Gambit is still in early development.**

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
  - `table` - The table to compare against when alternating.

- `FG.update_edition(old_card,new_card)`
  - Intended to be used to alternate cards and keep their editions. Changes the edition of a card based on the edition of another card.
  - `old_card` - The card the function is taking the edition from.
  - `new_card` - The card the function is applying the edition to.

- `FG.register_alternate(target_table, source_table)`
  - Intended to be used by modders to add their own entries to Fool's Gambit's internal tables. Takes two one-dimensional tables and appends them.
  - `target_table` - The table that entries are being added to.
  - `source_table` - The table of which entries are being taken from.
  - Example:
  ```lua
  local table_a = {
  k1 = "v1"
  }
  local table_b = {
  k2 = "v2"
  }
  FG.register_alternate(table_a, table_b)
  --[[
  Now table_a will be
  k1: v1
  k2: v2
  ]]--
  ```

- `FG.update_alternate_values(old_card,new_card)`
  - Intended to be used by modders to add retain scaling values when alternating jokers.
  - `old_card` - The card that values are taken from.
  - `new_card` - The card that values are being put into.