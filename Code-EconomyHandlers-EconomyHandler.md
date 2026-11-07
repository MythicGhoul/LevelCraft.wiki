# EconomyHandler — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EconomyHandlers/EconomyHandler.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EconomyHandlers/EconomyHandler.java` · **Package:** `EconomyHandlers` · **Lines:** 201.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPickup` | `EntityPickupItemEvent` |
| `onCoinBagClick` | `InventoryClickEvent` |

## Persistent data keys

| PDC key |
| --- |
| `coin_value` |

## Configuration paths read directly

| Path |
| --- |
| `Coin-Economy.Action-Bar-Minimum` |
| `Coin-Economy.Multipliers.Combat-Level` |
| `Player-Stats.` |
| `Coin-Economy.Multipliers.Rank-Path-Bonus` |
| `Coin-Economy.Path-Bonuses.` |
| `Coin-Economy.Multipliers.Prestige-Bonus` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onPickup(EntityPickupItemEvent e)` | `void` | public |
| `applyMultipliers(Player p, int base)` | `double` | private |
| `isCoin(ItemStack item)` | `boolean` | private |
| `getCoinValue(ItemStack item)` | `int` | private |
| `onCoinBagClick(InventoryClickEvent e)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `RankManagement.RankManager` |
| `Utils.Lang` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
