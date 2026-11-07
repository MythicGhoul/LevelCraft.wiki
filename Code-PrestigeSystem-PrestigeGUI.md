# PrestigeGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PrestigeSystem/PrestigeGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PrestigeSystem/PrestigeGUI.java` · **Package:** `PrestigeSystem` · **Lines:** 328.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PERK_SLOTS` | `int[]` | `{ 28, 29, 30, 32, 33, 34 }` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Enabled` |
| `World-Shrines.Enabled` |
| `Prestige.Ascension.Require-Race-And-Path` |
| `Prestige.Perks.MASTERY.XP-Bonus-Per-Level` |
| `Prestige.Reset.Mode` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player p)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `status(Player p)` | `ItemStack` | private |
| `scoreRequirement(Player p)` | `ItemStack` | private |
| `rankRequirement(Player p)` | `ItemStack` | private |
| `questRequirement(Player p)` | `ItemStack` | private |
| `bossRequirement(Player p)` | `ItemStack` | private |
| `coreRequirement(Player p)` | `ItemStack` | private |
| `shrineRequirement(Player p)` | `ItemStack` | private |
| `identityRequirement(Player p)` | `ItemStack` | private |
| `moneyRequirement(Player p)` | `ItemStack` | private |
| `perkItem(Player p, PrestigePerk perk)` | `ItemStack` | private |
| `perkEffectLore(Player p, PrestigePerk perk)` | `List<String>` | private |
| `ascendItem(Player p)` | `ItemStack` | private |
| `requirement(Material material, String name, boolean met, List<String> lore)` | `ItemStack` | private |
| `simple(Material material, String name, List<String> lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |
| `progress(int current, int required)` | `String` | private |
| `money(double amount)` | `String` | private |
| `number(double value)` | `String` | private |
| `resetModeDisplay()` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `RaceSystems.RaceManager` |
| `RankManagement.RankManager` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
