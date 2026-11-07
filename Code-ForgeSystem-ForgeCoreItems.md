# ForgeCoreItems — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ForgeSystem/ForgeCoreItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ForgeSystem/ForgeCoreItems.java` · **Package:** `ForgeSystem` · **Lines:** 315.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `forge_core` |
| `forge_core_tier` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |
| `Forge.Core-Items.` |
| `Forge.Cores.` |
| `Upgrade-Forge.Cores.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `createCore(Rarity rarity)` | `ItemStack` | public |
| `applyVisualData(ItemMeta meta, Rarity rarity)` | `void` | private |
| `isForgeCore(ItemStack item)` | `boolean` | public |
| `isCorrectCore(ItemStack item, Rarity neededTier)` | `boolean` | public |
| `getFallbackMaterial(Rarity rarity)` | `Material` | public |
| `getCustomModelData(Rarity rarity)` | `int` | public |
| `getModelName(Rarity rarity)` | `String` | private |
| `getDisplayName(Rarity rarity)` | `String` | private |
| `getLoreLineOne(Rarity rarity)` | `String` | private |
| `getLoreLineTwo(Rarity rarity)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.Rarity` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
