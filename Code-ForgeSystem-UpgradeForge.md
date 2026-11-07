# UpgradeForge — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ForgeSystem/UpgradeForge.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ForgeSystem/UpgradeForge.java` · **Package:** `ForgeSystem` · **Lines:** 634.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `Lang.get("Forge.Title")` |
| `SIZE` | `int` | `27` |
| `SLOT_CORE` | `int` | `12` |
| `SLOT_ITEM` | `int` | `14` |
| `SLOT_BUTTON` | `int` | `22` |
| `RNG` | `Random` | `new Random()` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player)` | `void` | public |
| `forgeGuide()` | `ItemStack` | private |
| `itemLabel()` | `ItemStack` | private |
| `coreLabel()` | `ItemStack` | private |
| `onClick(InventoryClickEvent e)` | `void` | public |
| `onDrag(InventoryDragEvent e)` | `void` | public |
| `onClose(InventoryCloseEvent e)` | `void` | public |
| `attemptUpgrade(Player p, Inventory inv)` | `void` | private |
| `updateButton(Player p, Inventory inv)` | `void` | private |
| `idleButton()` | `ItemStack` | private |
| `missingCoreButton()` | `ItemStack` | private |
| `missingItemButton()` | `ItemStack` | private |
| `maxedButton()` | `ItemStack` | private |
| `forgeButton(Player p, Rarity next, ItemStack core)` | `ItemStack` | private |
| `playForgeBar(Player p, Inventory inv, boolean success, int chance, ItemStack item, Rarity next)` | `void` | private |
| `run()` | `void` | public |
| `progressBar(int stage)` | `ItemStack` | private |
| `resultPane(String name, Material mat)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |
| `getSmithingLevel(Player p)` | `int` | private |
| `getNextRarity(Rarity r)` | `Rarity` | private |
| `isValidCore(ItemStack core, Rarity next)` | `boolean` | private |
| `getRequiredLevel(Rarity next)` | `int` | private |
| `getSuccessChance(Player player, Rarity next)` | `int` | private |
| `rollSuccess(Player p, Rarity r)` | `boolean` | private |
| `getRarity(ItemStack item)` | `Rarity` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
