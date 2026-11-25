# Decorative Books

[Home](Home)

**Decorative Books** are small floating books that animate like the book above a vanilla enchanting table. They are decorative, provide light, and count as bookshelves for the [Advanced Enchantment Table](Advanced-Enchantment-Table).

## Block

| Property | Value |
| --- | --- |
| Block id | `enchanters_bench:decorative_book` |
| Hardness | 1.5 |
| Light level | 15 |
| Render shape | Model |
| Block entity | Yes (`enchanters_bench:decorative_book`) |

The block has one block state property, `variant`, which selects the book texture. Every variant has its own item and its own loot table. When broken, the block drops the item for its current variant, subject to the usual explosion check.

The book floats above the block and opens when a player is within 3 blocks. It provides a comparator output of 15 while open and 0 otherwise.

## Variants

| Variant | Item id | Display name |
| --- | --- | --- |
| `bench` | `enchanters_bench:decorative_book_bench` | Enchanter's Bench Book |
| `vanilla` | `enchanters_bench:decorative_book_vanilla` | Enchant Book |
| `prismarine` | `enchanters_bench:decorative_book_prismarine` | Prismarine Book |
| `nether` | `enchanters_bench:decorative_book_nether` | Nether Book |
| `tartarite` | `enchanters_bench:decorative_book_tartarite` | Tartarite Book |
| `white` | `enchanters_bench:decorative_book_white` | Pale Book |
| `metal` | `enchanters_bench:decorative_book_metal` | Metal Book |

The `vanilla` variant uses the game's own enchanting table book texture; the other variants use the mod's own book textures.

## Crafting

Every variant except `tartarite` is crafted with the same shaped recipe: an Enchanted Book surrounded by eight of a material.

```text
. X .
X B X
. X .
```

| Variant | `X` |
| --- | --- |
| Enchanter's Bench Book (`bench`) | Glowstone Dust |
| Enchant Book (`vanilla`) | Book |
| Prismarine Book (`prismarine`) | Prismarine Shard |
| Nether Book (`nether`) | Nether Brick |
| Pale Book (`white`) | Paper |
| Metal Book (`metal`) | Iron Ingot |

`B` is an Enchanted Book in every recipe.

There is no crafting recipe for the **Tartarite Book**. It is available from the creative inventory.

## Adjusting the height

Right-click a decorative book while holding:

- a **Feather** to raise it by 0.05 blocks, up to +0.35;
- an **Iron Ingot** to lower it by 0.05 blocks, down to −0.35.

The height is saved with the block entity and is used both for the rendered book and for the block's shape.

## Enchantment power

A decorative book provides enchantment power through the `floatingBookPower` [configuration](Configuration) option, 1.0 by default. Bookshelves have a power of 1, so a decorative book can replace a bookshelf when placed in a valid bookshelf position around an Advanced Enchantment Table.
