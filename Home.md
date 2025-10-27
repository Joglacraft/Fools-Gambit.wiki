Welcome to the Fools-Gambit wiki!

This wiki is mainly intended for **mod developers**. If you are a player looking for information for jokers or aberration cards, check [this wiki](https://balatromods.miraheze.org/wiki/Fool%27s_Gambit) instead.

> [!Important]
> This page and the mod in general is still work in progress, so expect bugs and changes over time.

# Fool's Gambit API documentation
## Getting started
Firstly, it is important to note that one doesn't have to check if Foool's Gambit is installed, as the data stored will be primarely just a table stored in `card.config.fg_data`, which shouldn't cause any issues unless another mod is trying to read from it.

To make Fool's Gambit recognize a certain joker, be it being or not an alternate as well as marking the corresponding alternate card, just add a `fg_data` table inside the `config` definition of your entry.

```lua
SMODS.Joker{
  config = {
    fg_data = {}, -- Data FG reads to know how to treat your joker.
    extra = {} -- Your other variables, as explained in the SMODS wiki
  }
  -- etc
}