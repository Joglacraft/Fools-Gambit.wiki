For all intends and purposes, if you are interacting with any of Fool's Gambit's functions, you'll want to prefix it with `FG`. This is mainly done to prevent clashing with other mods.

**IMPORTANT: All these functions are subject to change in the future, as Fool's Gambit is still in early development.**

Note: parameters listed as "card" refers to the card objects withim the game.

- `FG.get_equivalent(key, table, passing?)`
  - Gets the opposite value of a table.
  - `key`- String. The entry of the table, be it key or value, that is being passed to the function.
  - `table` - Table. The table the function should compare against.
  - `passing` - String Optional. A string being `k` for key or `v`for value, Tells the function if `key` is acting as the key or the value of the table. If absent, will assume based on the first matching entry specified `table`.
  - Example:
  ```lua
  FG.joker_equivalents = {
  j_joker = 'j_fg_joker'
  }
  FG.get_equivalent('j_fg_joker', FG.joker_equivalents, 'v')
  -- Key provided is 'j_fg_joker'
  -- Table to look from is 'FG.joker_equivalents'
  -- Key passed is a table's value. Passing is 'v'
  -- Returns j_joker
  ```

- `FG.alternate_card(card, ref?)`
  - Allows to switch any given card to its alternate version. Does **not** include enhancements, editions and seals.
  - `card` - Table. The card instance that should be alternated.
  - `ref = FG.joker_equivalents` - Table. (Optional) The table with original<>alternate pairs that should be used when alternating.
  - Returns a table with the original and alternate card.

- `FG.update_edition(source, target?)`
  - Intended to be used to alternate cards and keep their editions. Changes the edition of a card based on the edition of another card.
  - `source` - Table|card. The card the function is taking the edition from.
  - `target = source` - Table|card. The card the function is applying the edition to.

- `FG.alternate_edition(source, target?, ref?)`
  - Changes and alternates the edition of a card based on the edition of another card.
  - `source` - Table|card.  The card the function is taking the edition from.
  - `target = source` - Table|card. The card the function is applying the edition to.
  - `ref = FG.edition_equivalents` - Table. The table to use to alternate editions with.

- `FG.update_enhancement(source, target?)`
  - Intended to be used to alternate cards and keep their enhancements. Changes the enhancement of a card based on the edition of another card.
  - `source` - Table|card. The card the function is taking the edition from.
  - `target = source` - Table|card. The card the function is applying the edition to.

- `FG.alternate_enhancement(source, target?, ref?)`
  - Changes and alternates the enhancement of a card based on the enhancement of another card.
  - `source` - Table|card.  The card the function is taking the edition from.
  - `target = source` - Table|card. The card the function is applying the edition to.
  - `ref = FG.enhancement_equivalents` - Table. The table to use to alternate editions with.


- `FG.register_alternate(target_table, source_table)`
  - Intended to be used by modders to add their own entries to Fool's Gambit's internal tables. Takes two one-dimensional tables and appends them.
  - `target_table` - Table. The table that entries are being added to.
  - `source_table` - Table. The table of which entries are being taken from.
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

- `FG.update_alternate_values(old_card, new_card)`
  - Intended to be used by modders to add retain scaling values when alternating jokers.
  - `old_card` - Table. The card that values are taken from.
  - `new_card` - Table. The card that values are being put into.