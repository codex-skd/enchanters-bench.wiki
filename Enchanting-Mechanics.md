# Enchanting Mechanics

[Home](Home)

This page describes which items and enchantments the [Advanced Enchantment Table](Advanced-Enchantment-Table) accepts, and how the experience cost is calculated.

## Accepted items

An item can be placed in the enchanting slot when it is:

- enchantable in vanilla terms,
- already enchanted,
- a Book, or
- an Enchanted Book,

and it is not blacklisted in the [configuration](Configuration). The slot holds one item at a time.

## Available enchantments

The table iterates over every enchantment registered in the world's enchantment registry and offers an enchantment when:

- it is not blacklisted,
- the item supports that enchantment (`ItemStack#supportsEnchantment`), and
- it is not a treasure enchantment, or it is a curse during a full-moon night, or the table is in daylight above a valid precious-material floor (see below).

The final list is passed through the `AvailableEnchantmentsEvent`, so mods can add or remove entries. See [API](API).

### Treasure enchantments

A treasure enchantment is offered when either:

- it is a curse and the current night is a **full-moon night near midnight**, or
- it is daytime and the 3 × 3 blocks directly beneath the table are all in the `minecraft:beacon_base_blocks` tag.

"Near midnight" means the world's time of day is between 0.40 and 0.60 and the moon phase is full (phase 0). In the interface, such a night is also indicated by the enchant button using a bone icon.

### Curses

The availability rule gives curses a special case: a curse that is also tagged as treasure is accepted during a full-moon night near midnight. Curses have a higher cost (see the curse factor below), and reducing or removing a curse is charged as if applying the removed levels.

## Experience cost

The cost is calculated per enchantment and per number of new levels. For each enchantment:

```text
cost = baseCost × max(11 − weight, 1) × newLevels × costFactor
```

Then:

- if the enchantment is a curse, `cost` is multiplied by `curseFactor`;
- otherwise, if it is a treasure enchantment, `cost` is multiplied by `treasureFactor`.

`weight` is the enchantment's data-driven weight, `newLevels` is the number of levels being added above the item's original level, and the other values come from the [configuration](Configuration). Each individual result is passed through the `EnchantmentCostEvent`, which can change it (see [API](API)).

Only levels above the item's original level are charged. Lowering or removing a non-curse enchantment costs nothing and gives no experience back. Lowering a curse is charged.

### Discount from enchantment power

The table's enchantment power is calculated from the valid bookshelf positions around it, using the same placement rules as the vanilla enchanting table. Each vanilla bookshelf provides 1 power. Each [Decorative Book](Decorative-Books) provides the configured `floatingBookPower` (1.0 by default).

The total cost is reduced by 1% per point of enchantment power:

```text
finalCost = cost − cost × power / 100
```

The discount shown in the interface is capped at 30, while the cost calculation uses the full power of all valid bookshelf positions.

### Payment

- The cost is measured in **experience points**, not experience levels.
- Survival players must have at least the full cost; otherwise the enchantment is not applied.
- Creative players pay nothing and can enchant without experience.
- Applying enchantments replaces the item's enchantment set with the selected one and then recalculates the interface state.
