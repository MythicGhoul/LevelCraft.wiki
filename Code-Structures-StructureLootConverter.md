# StructureLootConverter — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Structures/StructureLootConverter.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Structures/StructureLootConverter.java` · **Package:** `Structures` · **Lines:** 276.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `ROOT` | `String` | `"Structure-Loot."` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `resolveTableTier(String fullId, String path)` | `int` | private |
| `isConvertible(ItemStack stack)` | `boolean` | private |
| `isEquipment(Material material)` | `boolean` | private |
| `rollRarity(int tier)` | `Rarity` | private |
| `defaultWeight(int tier, String rarity)` | `double` | private |
| `clampTier(int tier)` | `int` | private |
| `clamp(double value, double min, double max)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
