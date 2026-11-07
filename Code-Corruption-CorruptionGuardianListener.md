# CorruptionGuardianListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionGuardianListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionGuardianListener.java` · **Package:** `Corruption` · **Lines:** 346.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onGuardianHit` | `EntityDamageByEntityEvent` |
| `onGuardianDeath` | `EntityDeathEvent` |

## Persistent data keys

| PDC key |
| --- |
| `corruption_guardian` |
| `corrupted_mob` |
| `corruption_id` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Guardian-Rewards.Clear-Vanilla-Drops` |
| `Corruption.Guardian-Rewards.Enabled` |
| `Corruption.Guardian-Rewards.Rolls` |
| `Corruption.Guardian-Rewards.Max-Drops` |
| `Corruption.Guardian-Rewards.Bonus-Roll-Chance-Per-Level` |
| `Corruption.Guardian-Rewards.Announce-Drops` |
| `Corruption.Guardian-Rewards.Effects` |
| `Corruption.Guardian.Name` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onGuardianHit(EntityDamageByEntityEvent event)` | `void` | public |
| `onGuardianDeath(EntityDeathEvent event)` | `void` | public |
| `dropGuardianRewards(Location loc, CorruptionData data)` | `void` | private |
| `createRandomMiscItem()` | `ItemStack` | private |
| `dropMiscItem(Location loc, ItemStack reward)` | `void` | private |
| `getItemName(ItemStack item)` | `String` | private |
| `playGuardianRewardEffects(Location loc)` | `void` | private |
| `getDisplayHealth(LivingEntity guardian)` | `double` | private |
| `getDisplayMaxHealth(LivingEntity guardian)` | `double` | private |
| `updateGuardianName(LivingEntity guardian, CorruptionData data)` | `void` | private |
| `saveGuardianCurrentHealth(LivingEntity guardian, CorruptionData data)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.MiscItems` |
| `PrestigeSystem.PrestigeManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
