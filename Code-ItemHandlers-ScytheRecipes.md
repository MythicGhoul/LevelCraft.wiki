# ScytheRecipes — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/ScytheRecipes.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/ScytheRecipes.java` · **Package:** `ItemHandlers` · **Lines:** 505.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPrepareScythe` | `PrepareItemCraftEvent` |
| `onScytheShiftCraft` | `CraftItemEvent` |
| `onScytheCraft` | `CraftItemEvent` |
| `onScytheSwing` | `PlayerAnimationEvent` |

## Persistent data keys

| PDC key |
| --- |
| `scythe` |
| `scythe_model` |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `registerRecipe()` | `void` | public |
| `onPrepareScythe(PrepareItemCraftEvent event)` | `void` | public |
| `onScytheShiftCraft(CraftItemEvent event)` | `void` | public |
| `onScytheCraft(CraftItemEvent event)` | `void` | public |
| `onScytheSwing(PlayerAnimationEvent event)` | `void` | public |
| `createScythe(Rarity rarity)` | `ItemStack` | public |
| `createBaseScythe()` | `ItemStack` | public |
| `applyScytheAppearanceFromRarity(ItemStack item)` | `void` | private |
| `getRarity(ItemMeta meta)` | `Rarity` | private |
| `modelForRarity(Rarity rarity)` | `int` | private |
| `setModel(ItemMeta meta, int modelNumber)` | `void` | private |
| `isScythe(ItemStack item)` | `boolean` | public |
| `getScytheModel(ItemStack item)` | `int` | public |
| `isScytheRecipe(org.bukkit.inventory.Recipe recipe)` | `boolean` | private |
| `getMaxCraftAmount(CraftingInventory inventory)` | `int` | private |
| `consumeIngredients(CraftingInventory inventory, int crafts)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `PlayerSkills.Crafting` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
