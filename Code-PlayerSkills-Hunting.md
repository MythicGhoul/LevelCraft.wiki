# Hunting — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Hunting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Hunting.java` · **Package:** `PlayerSkills` · **Lines:** 269.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onKill` | `EntityDeathEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RNG` | `Random` | `new Random()` |

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onKill(EntityDeathEvent e)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `getMobLevel(Entity entity)` | `int` | private |
| `applyMobLevelExpBonus(int baseXP, int mobLevel)` | `int` | private |
| `getXP(String path)` | `int` | private |
| `rollCleanSkinning(Entity dead)` | `void` | private |
| `rollButchersCut(Entity dead)` | `void` | private |
| `rollForagerLoot(Entity dead, Player player)` | `void` | private |
| `rollHunterCache(Entity dead, Player player)` | `void` | private |
| `drop(Entity entity, Material mat, int min, int max)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
