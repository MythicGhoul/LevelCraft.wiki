# All Custom Crafting and Recycling Recipes

Each craft here is traced to a `ShapedRecipe` declaration in the **uploaded Java source**. The grid shows the exact shape passed to Bukkit, including empty spaces. For custom ingredients marked ExactChoice, substituting an ordinary base block will fail.

### [Reinforced Furnace](Recipe-Reinforced-Furnace)

```text
[I] [I] [I]
[I] [F] [I]
[I] [I] [I]
```

| Key | Ingredient |
| --- | --- |
| I | IRON_INGOT |
| F | FURNACE |

Requires Smithing level 5 to operate

### [Tempered Furnace](Recipe-Tempered-Furnace)

```text
[C] [C] [C]
[I] [F] [I]
[C] [C] [C]
```

| Key | Ingredient |
| --- | --- |
| C | COPPER_BLOCK |
| I | IRON_BLOCK |
| F | **Reinforced Furnace** (ExactChoice; cannot substitute vanilla furnace) |

Requires Smithing 10

### [Runic Furnace](Recipe-Runic-Furnace)

```text
[R] [B] [R]
[D] [F] [D]
[R] [B] [R]
```

| Key | Ingredient |
| --- | --- |
| R | REDSTONE_BLOCK |
| B | BLAZE_ROD |
| D | DIAMOND |
| F | **Tempered Furnace** (ExactChoice) |

Requires Smithing 20

### [Infernal Furnace](Recipe-Infernal-Furnace)

```text
[O] [E] [O]
[N] [F] [N]
[O] [E] [O]
```

| Key | Ingredient |
| --- | --- |
| O | OBSIDIAN |
| E | ECHO_SHARD |
| N | NETHERITE_SCRAP |
| F | **Runic Furnace** (ExactChoice) |

Requires Smithing 35

### [Mythic Furnace](Recipe-Mythic-Furnace)

```text
[N] [S] [N]
[E] [F] [E]
[N] [S] [N]
```

| Key | Ingredient |
| --- | --- |
| N | NETHERITE_INGOT |
| S | NETHER_STAR |
| E | ECHO_SHARD |
| F | **Infernal Furnace** (ExactChoice) |

Requires Smithing 50

### [Arcane Wand](Recipe-Arcane-Wand)

```text
[ ] [A] [ ]
[ ] [B] [ ]
[ ] [S] [ ]
```

| Key | Ingredient |
| --- | --- |
| A | AMETHYST_SHARD |
| B | BLAZE_POWDER |
| S | STICK |

One universal wand; spells are learned separately

### [Transmutation Chest](Recipe-Transmutation-Chest)

```text
[D] [E] [D]
[A] [C] [A]
[D] [N] [D]
```

| Key | Ingredient |
| --- | --- |
| D | DIAMOND_BLOCK |
| E | ECHO_SHARD |
| A | AMETHYST_BLOCK |
| C | ENDER_CHEST |
| N | NETHERITE_INGOT |

Produces the special item data-linked Transmutation Chest

### [Netherite Scythe](Recipe-Netherite-Scythe)

```text
[N] [N] [N]
[ ] [ ] [S]
[ ] [ ] [S]
```

| Key | Ingredient |
| --- | --- |
| N | NETHERITE_INGOT |
| S | STICK |

Preview is Common; actual rarity assigned on craft

### [Chainmail Helmet](Recipe-Chainmail-Helmet)

```text
[C] [C] [C]
[C] [ ] [C]
```

| Key | Ingredient |
| --- | --- |
| C | IRON_CHAIN |

Vanilla chainmail item with LevelCraft rarity applied on crafted equipment

### [Chainmail Chestplate](Recipe-Chainmail-Chestplate)

```text
[C] [ ] [C]
[C] [C] [C]
[C] [C] [C]
```

| Key | Ingredient |
| --- | --- |
| C | IRON_CHAIN |

Crafted equipment eligible for rarity

### [Chainmail Leggings](Recipe-Chainmail-Leggings)

```text
[C] [C] [C]
[C] [ ] [C]
[C] [ ] [C]
```

| Key | Ingredient |
| --- | --- |
| C | IRON_CHAIN |

Crafted equipment eligible for rarity

### [Chainmail Boots](Recipe-Chainmail-Boots)

```text
[C] [ ] [C]
[C] [ ] [C]
```

| Key | Ingredient |
| --- | --- |
| C | IRON_CHAIN |

Crafted equipment eligible for rarity

### [Coal Block from Charcoal](Recipe-Coal-Block-from-Charcoal)

```text
[C] [C] [C]
[C] [C] [C]
[C] [C] [C]
```

| Key | Ingredient |
| --- | --- |
| C | CHARCOAL |

Nine charcoal craft a Coal Block

### [Late-game Elytra](Recipe-Late-game-Elytra)

```text
[M] [N] [M]
[S] [X] [S]
[E] [D] [E]
```

| Key | Ingredient |
| --- | --- |
| M | PHANTOM_MEMBRANE |
| N | NETHERITE_INGOT |
| S | SHULKER_SHELL |
| X | NETHER_STAR |
| E | END_CRYSTAL |
| D | DRAGON_BREATH |

End-game rarity-eligible Elytra

## Gear recycling registrations

`ChainmailRecipes` also registers smelting/recycling for eligible tools/armor: the resulting material and amount are listed for every explicit Java call.

| Recipe key | Equipment input | Recovered material | Quantity |
| --- | --- | --- | --- |
| recycle_copper_sword | COPPER_SWORD | COPPER_INGOT | 2 |
| recycle_copper_pickaxe | COPPER_PICKAXE | COPPER_INGOT | 3 |
| recycle_copper_axe | COPPER_AXE | COPPER_INGOT | 3 |
| recycle_copper_shovel | COPPER_SHOVEL | COPPER_INGOT | 1 |
| recycle_copper_hoe | COPPER_HOE | COPPER_INGOT | 2 |
| recycle_copper_helmet | COPPER_HELMET | COPPER_INGOT | 5 |
| recycle_copper_chestplate | COPPER_CHESTPLATE | COPPER_INGOT | 8 |
| recycle_copper_leggings | COPPER_LEGGINGS | COPPER_INGOT | 7 |
| recycle_copper_boots | COPPER_BOOTS | COPPER_INGOT | 4 |
| recycle_iron_sword | IRON_SWORD | IRON_INGOT | 2 |
| recycle_iron_pickaxe | IRON_PICKAXE | IRON_INGOT | 3 |
| recycle_iron_axe | IRON_AXE | IRON_INGOT | 3 |
| recycle_iron_shovel | IRON_SHOVEL | IRON_INGOT | 1 |
| recycle_iron_hoe | IRON_HOE | IRON_INGOT | 2 |
| recycle_iron_helmet | IRON_HELMET | IRON_INGOT | 5 |
| recycle_iron_chestplate | IRON_CHESTPLATE | IRON_INGOT | 8 |
| recycle_iron_leggings | IRON_LEGGINGS | IRON_INGOT | 7 |
| recycle_iron_boots | IRON_BOOTS | IRON_INGOT | 4 |
| recycle_gold_sword | GOLDEN_SWORD | GOLD_INGOT | 2 |
| recycle_gold_pickaxe | GOLDEN_PICKAXE | GOLD_INGOT | 3 |
| recycle_gold_axe | GOLDEN_AXE | GOLD_INGOT | 3 |
| recycle_gold_shovel | GOLDEN_SHOVEL | GOLD_INGOT | 1 |
| recycle_gold_hoe | GOLDEN_HOE | GOLD_INGOT | 2 |
| recycle_gold_helmet | GOLDEN_HELMET | GOLD_INGOT | 5 |
| recycle_gold_chestplate | GOLDEN_CHESTPLATE | GOLD_INGOT | 8 |
| recycle_gold_leggings | GOLDEN_LEGGINGS | GOLD_INGOT | 7 |
| recycle_gold_boots | GOLDEN_BOOTS | GOLD_INGOT | 4 |
| recycle_diamond_sword | DIAMOND_SWORD | DIAMOND | 2 |
| recycle_diamond_pickaxe | DIAMOND_PICKAXE | DIAMOND | 3 |
| recycle_diamond_axe | DIAMOND_AXE | DIAMOND | 3 |
| recycle_diamond_shovel | DIAMOND_SHOVEL | DIAMOND | 1 |
| recycle_diamond_hoe | DIAMOND_HOE | DIAMOND | 2 |
| recycle_diamond_helmet | DIAMOND_HELMET | DIAMOND | 5 |
| recycle_diamond_chestplate | DIAMOND_CHESTPLATE | DIAMOND | 8 |
| recycle_diamond_leggings | DIAMOND_LEGGINGS | DIAMOND | 7 |
| recycle_diamond_boots | DIAMOND_BOOTS | DIAMOND | 4 |

## Other furnace processing

`rotten_flesh_to_leather`: raw `ROTTEN_FLESH` → `LEATHER` ×1 with 0.35 XP and 200 cook ticks. Other resources may be registered at runtime depending on material support and server API.

[Recipe system](Recipe-System) · [Furnace tiers](Tiered-Furnaces) · [Transmutation](Transmutation-and-Aether)
