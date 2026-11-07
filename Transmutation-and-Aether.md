# Transmutation Chest, Aether Values and Automated Crafting

*[Economy](Home) · [All articles](All-Pages)*

> **Source of truth:** `TransmutationSystem/*` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The Transmutation Chest is a special `ENDER_CHEST` identified by PDC key `transmutation_chest`. It stores an **Aether** balance per owner and provides a GUI to break down eligible items and create materials/items at cost.

## Economics

- Breakdown normally returns a fraction of an item's stored value.
- Re-creation costs more than breakdown, by category multipliers; this is a deliberate sink, not a free item-duplication loop.
- Equipment valuation can take rarity, Power Level and remaining durability into account.
- Unsupported/unrecognized items may use fallbacks or be blocked according to the value resolver.
- Ownership and hopper automation are controlled by the config and listener.

## Default dynamically generated `transmutation.yml`

The plugin writes these values on the first load (there is no shipped `transmutation.yml` in the ZIP):

| Configuration key | Generated default expression |
| --- | --- |
| Settings.Breakdown-Return-Multiplier | 0.60D |
| Settings.Maximum-Aether-Balance | 2_000_000_000L |
| Settings.Minimum-Crafting-Level | 0 |
| Settings.Soul-Sacrifice-Keep-At-Least | 0 |
| Settings.Soul-Confirmation-Seconds | 5 |
| Automation.Enabled | true |
| Automation.Interval-Ticks | 10L |
| Automation.Items-Per-Cycle | 64 |
| Automation.Hopper-Items-Per-Cycle | 64 |
| Automation.Owner-Only | true |
| Automation.Effects | true |
| Creation-Multipliers.VANILLA | 1.75D |
| Creation-Multipliers.GEM | 2.25D |
| Creation-Multipliers.FORGE_CORE | 2.50D |
| Creation-Multipliers.SOUL_ITEM | 2.75D |
| Creation-Multipliers.WAND | 2.50D |
| Creation-Multipliers.RARITY_GEAR | 2.25D |
| Creation-Multipliers.MISC | 2.25D |
| Creation-Multipliers.TIERED_FURNACE | 2.25D |
| Creation-Multipliers.PLAYER_SOUL | 3.00D |
| Rarity-Multipliers.COMMON | 1.00D |
| Rarity-Multipliers.UNCOMMON | 1.25D |
| Rarity-Multipliers.RARE | 1.60D |
| Rarity-Multipliers.EPIC | 2.10D |
| Rarity-Multipliers.LEGENDARY | 3.00D |
| Rarity-Multipliers.MASTERCRAFT | 4.50D |
| Rarity-Multipliers.VOIDTOUCHED | 7.00D |
| Power.Enabled | true |
| Power.Per-Level-Multiplier | 0.030D |
| Values.Gems.Base.WEAPON | 5_000L |
| Values.Gems.Base.ARMOR | 5_000L |
| Values.Gems.Base.TOOL | 4_500L |
| Values.Gems.Base.FISHING_ROD | 4_500L |
| Values.Gems.Base.UNIVERSAL | 5_500L |
| Values.Gems.Tier-Multiplier.1 | 1.0D |
| Values.Gems.Tier-Multiplier.2 | 4.0D |
| Values.Gems.Tier-Multiplier.3 | 16.0D |
| Values.Forge-Cores.UNCOMMON | 15_000L |
| Values.Forge-Cores.RARE | 40_000L |
| Values.Forge-Cores.EPIC | 100_000L |
| Values.Forge-Cores.LEGENDARY | 250_000L |
| Values.Forge-Cores.MASTERCRAFT | 750_000L |
| Values.Souls.SOUL_FRAGMENT | 25_000L |
| Values.Souls.PURIFIED_SOUL | 250_000L |
| Values.Souls.PLAYER_SOUL | 250_000L |
| Values.Souls.Default-Physical-Soul | 100_000L |
| Values.Wands.Universal | 100_000L |
| Values.Misc.Default-Base-Value | 20_000L |
| Values.Tiered-Furnaces.Default-Base-Value | 35_000L |
| Values.Misc.Overrides.createPhoenixFeather | 180_000L |
| Values.Misc.Overrides.createBloodPactCharm | 100_000L |
| Values.Misc.Overrides.createCorruptionLens | 125_000L |
| Values.Misc.Overrides.createRecallStone | 60_000L |
| Values.Misc.Overrides.createFrostCore | 85_000L |
| Values.Misc.Overrides.createSoulLantern | 45_000L |
| Values.Misc.Overrides.createVoidPearl | 45_000L |
| Values.Misc.Overrides.createManaCrystal | 30_000L |
| Values.Gear.WOODEN | 600L |
| Values.Gear.STONE | 900L |
| Values.Gear.COPPER | 1_400L |
| Values.Gear.IRON | 3_000L |
| Values.Gear.GOLDEN | 3_500L |
| Values.Gear.LEATHER | 1_200L |
| Values.Gear.CHAINMAIL | 2_000L |
| Values.Gear.DIAMOND | 10_000L |
| Values.Gear.NETHERITE | 35_000L |
| Values.Gear.BOW | 4_500L |
| Values.Gear.CROSSBOW | 6_500L |
| Values.Gear.TRIDENT | 18_000L |
| Values.Gear.MACE | 25_000L |
| Values.Gear.SHIELD | 5_000L |
| Values.Gear.ELYTRA | 45_000L |
| Values.Gear.FISHING_ROD | 4_000L |

## Vanilla breakdown values

Below is the complete material value override list declared in code:

| Material | Base value |
| --- | --- |
| COBBLESTONE | 2L |
| STONE | 3L |
| DEEPSLATE | 4L |
| COAL | 20L |
| CHARCOAL | 16L |
| RAW_COPPER | 18L |
| COPPER_INGOT | 24L |
| RAW_IRON | 38L |
| IRON_INGOT | 50L |
| RAW_GOLD | 95L |
| GOLD_INGOT | 125L |
| REDSTONE | 12L |
| LAPIS_LAZULI | 18L |
| QUARTZ | 22L |
| AMETHYST_SHARD | 35L |
| EMERALD | 450L |
| DIAMOND | 900L |
| ANCIENT_DEBRIS | 7_500L |
| NETHERITE_SCRAP | 8_500L |
| NETHERITE_INGOT | 38_000L |
| ECHO_SHARD | 10_000L |
| NETHER_STAR | 80_000L |
| TOTEM_OF_UNDYING | 45_000L |
| HEART_OF_THE_SEA | 18_000L |
| NAUTILUS_SHELL | 2_000L |
| BLAZE_ROD | 350L |
| GHAST_TEAR | 1_000L |
| ENDER_PEARL | 250L |
| ENDER_EYE | 800L |
| PRISMARINE_CRYSTALS | 120L |
| PRISMARINE_SHARD | 80L |
| SHULKER_SHELL | 4_000L |
| PHANTOM_MEMBRANE | 700L |
| WITHER_SKELETON_SKULL | 12_000L |

## Ownership, recipes and integrity

Source: `TransmutationChestItems.java`, `TransmutationManager.java`, `TransmutationProcessor.java`, `TransmutationValueService.java`, `TransmutationAccountStore.java`, `TransmutationBlockStore.java`, and `TransmutationConfig.java`.

[Equipment rarities](Equipment-Rarities) · [Souls](Coin-Economy-and-Souls)

---

[← Wiki home](Home) · [All pages](All-Pages)

[Transmutation Chest recipe](Recipe-Transmutation-Chest)
