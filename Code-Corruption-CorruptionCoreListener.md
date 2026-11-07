# CorruptionCoreListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionCoreListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionCoreListener.java` · **Package:** `Corruption` · **Lines:** 174.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onCoreBreak` | `BlockBreakEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Core-Rewards.Enabled` |
| `Corruption.Core-Rewards.Rolls` |
| `Corruption.Core-Rewards.Max-Drops` |
| `Corruption.Core-Rewards.Bonus-Roll-Chance-Per-Level` |
| `Corruption.Core-Rewards.Announce-Drops` |
| `Corruption.Core-Rewards.Effects` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCoreBreak(BlockBreakEvent event)` | `void` | public |
| `dropCoreRewards(CorruptionData data, Location loc)` | `void` | private |
| `dropReward(Location loc, ItemStack reward)` | `void` | private |
| `getItemName(ItemStack item)` | `String` | private |
| `playCoreRewardEffects(Location loc)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.CorruptionCoreWeapons` |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
