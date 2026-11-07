# GuildLootManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EconomyHandlers/GuildLootManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EconomyHandlers/GuildLootManager.java` · **Package:** `EconomyHandlers` · **Lines:** 510.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `KEY_MARKER` | `String` | `"guild_loot"` |
| `KEY_LOOT_ID` | `String` | `"guild_loot_id"` |
| `KEY_RARITY` | `String` | `"guild_loot_rarity"` |

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |
| `corrupted_mob` |
| `corruption_mob_level` |

## Configuration paths read directly

| Path |
| --- |
| `Settings.Enabled` |
| `Loot` |
| `Settings.Drop-Chance.Boss` |
| `Settings.Drop-Chance.Corrupted` |
| `Settings.Drop-Chance.Hostile` |
| `Settings.Drop-Chance.Passive` |
| `Settings.Boss-Rolls` |
| `Settings.Corrupted-Rolls` |
| `Settings.Rarity-Uses-Mob-Level` |
| `Settings.Corrupted-Rarity-Level-Bonus` |
| `Settings.Boss-Rarity-Level-Bonus` |
| `Settings.Level-Scaling.Enabled` |
| `Settings.Level-Scaling.Level-50-Multipliers.` |
| `Settings.Rarity-Context-Multipliers.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `isEnabled()` | `boolean` | public |
| `isGuildLoot(ItemStack item)` | `boolean` | public |
| `getLootId(ItemStack item)` | `String` | public |
| `getRarity(ItemStack item)` | `GuildLootRarity` | public |
| `getUnitValue(ItemStack item)` | `double` | public |
| `getStackValue(ItemStack item)` | `double` | public |
| `getDefinition(String id)` | `LootDefinition` | public |
| `getDefinitions()` | `List<LootDefinition>` | public |
| `getDefinitionCountsByRarity()` | `Map<GuildLootRarity, Integer>` | public |
| `rollDefinition(LivingEntity entity)` | `LootDefinition` | public |
| `createLoot(LivingEntity source, LootDefinition definition)` | `ItemStack` | public |
| `createLoot(String lootId, int amount)` | `ItemStack` | public |
| `createLoot(LootDefinition definition, int amount)` | `ItemStack` | public |
| `refreshItem(ItemStack item)` | `ItemStack` | public |
| `refreshPlayerLoot(org.bukkit.entity.Player player)` | `void` | public |
| `getDropChance(LivingEntity entity)` | `double` | public |
| `getRollCount(LivingEntity entity)` | `int` | public |
| `canDropFrom(LivingEntity entity)` | `boolean` | public |
| `rollRarity(LivingEntity entity)` | `GuildLootRarity` | public |
| `defaultRarityWeight(GuildLootRarity rarity)` | `double` | private |
| `defaultMinimumLevel(GuildLootRarity rarity)` | `int` | private |
| `defaultLevel50Multiplier(GuildLootRarity rarity)` | `double` | private |
| `defaultContextMultiplier(String context, GuildLootRarity rarity)` | `double` | private |
| `getMobLevel(LivingEntity entity)` | `int` | public |
| `isCorrupted(LivingEntity entity)` | `boolean` | public |
| `isBoss(LivingEntity entity)` | `boolean` | public |
| `formatMoney(double amount)` | `String` | public |
| `applyVisuals(ItemMeta meta, LootDefinition definition)` | `void` | private |
| `definitionsFor(GuildLootRarity rarity)` | `List<LootDefinition>` | private |
| `weightedPick(List<LootDefinition> candidates)` | `LootDefinition` | private |
| `indexOf(GuildLootRarity[] values, GuildLootRarity target)` | `int` | private |
| `clampChance(double chance)` | `double` | private |
| `RarityWeight(GuildLootRarity rarity, double weight)` | `record` | private |
| `LootDefinition(String id, String name, GuildLootRarity rarity, double value, double weight, String model, Material material)` | `record` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
