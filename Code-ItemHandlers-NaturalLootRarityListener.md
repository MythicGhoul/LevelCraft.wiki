# NaturalLootRarityListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/NaturalLootRarityListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/NaturalLootRarityListener.java` · **Package:** `ItemHandlers` · **Lines:** 141.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onLootGenerate` | `LootGenerateEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onLootGenerate(LootGenerateEvent event)` | `void` | public |
| `rollUpgradeChance(LootGenerateEvent event)` | `boolean` | private |
| `rollRarity(LootGenerateEvent event)` | `Rarity` | private |
| `isUpgradeableLoot(Material material)` | `boolean` | private |
| `getLootTableName(LootGenerateEvent event)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
