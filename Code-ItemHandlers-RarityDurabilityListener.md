# RarityDurabilityListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/RarityDurabilityListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/RarityDurabilityListener.java` · **Package:** `ItemHandlers` · **Lines:** 135.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onItemDamage` | `PlayerItemDamageEvent` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onItemDamage(PlayerItemDamageEvent event)` | `void` | public |
| `isProtectedItem(Material material)` | `boolean` | private |
| `getRarity(ItemStack item)` | `Rarity` | private |
| `getDurabilityLossMultiplier(Rarity rarity)` | `double` | private |
| `rollReducedDamage(int originalDamage, double multiplier)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
