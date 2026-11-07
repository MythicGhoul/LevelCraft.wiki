# PassiveArmorRepair — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/PassiveArmorRepair.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/PassiveArmorRepair.java` · **Package:** `Utils` · **Lines:** 296.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPlayerMove` | `PlayerMoveEvent` |
| `onPlayerDamaged` | `EntityDamageEvent` |
| `onPlayerDealsDamage` | `EntityDamageByEntityEvent` |
| `onQuit` | `PlayerQuitEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CONFIG_PATH` | `String` | `"Passive-Armor-Repair."` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `run()` | `void` | public |
| `tryRepair(Player player, long now)` | `void` | private |
| `hasBeenStillLongEnough(Player player, long now)` | `boolean` | private |
| `hasBeenOutOfCombatLongEnough(Player player, long now)` | `boolean` | private |
| `findMostDamagedEquippedItem(Player player)` | `RepairTarget` | private |
| `onPlayerMove(PlayerMoveEvent event)` | `void` | public |
| `onPlayerDamaged(EntityDamageEvent event)` | `void` | public |
| `onPlayerDealsDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `getResponsiblePlayer(Entity damager)` | `Player` | private |
| `markCombat(Player player)` | `void` | private |
| `getTotalExperience(Player player)` | `int` | private |
| `setTotalExperience(Player player, int totalExperience)` | `void` | private |
| `getExperienceAtStartOfLevel(int level)` | `int` | private |
| `getExperienceToNextLevel(int level)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
