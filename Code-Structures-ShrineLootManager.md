# ShrineLootManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Structures/ShrineLootManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Structures/ShrineLootManager.java` · **Package:** `Structures` · **Lines:** 264.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `World-Shrines.Loot.Min-Rolls` |
| `World-Shrines.Loot.Max-Rolls` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `rollReward(int tier)` | `ItemStack` | private |
| `createGem(int tier)` | `ItemStack` | private |
| `createRarityGear(int tier)` | `ItemStack` | private |
| `rollRarity(int tier)` | `Rarity` | private |
| `createGuildLoot(int tier)` | `ItemStack` | private |
| `guildRarityAllowed(String rarity, int tier)` | `boolean` | private |
| `createMisc(int tier)` | `ItemStack` | private |
| `createSpellTome(int tier)` | `ItemStack` | private |
| `spellTierValue(SpellData spell)` | `int` | private |
| `createWand()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `EconomyHandlers.GuildLootManager` |
| `ItemHandlers.MiscItems` |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `MagicItems.SpellData` |
| `MagicItems.SpellRegistry` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
