# Excavation — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Excavation.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Excavation.java` · **Package:** `PlayerSkills` · **Lines:** 245.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onBlockBreak` | `BlockBreakEvent` |
| `onShovelDamage` | `PlayerItemDamageEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RNG` | `Random` | `new Random()` |

## Configuration paths read directly

| Path |
| --- |
| `Excavation.Blocks.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onBlockBreak(BlockBreakEvent event)` | `void` | public |
| `onShovelDamage(PlayerItemDamageEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `rollPebbleFinds(Block block)` | `void` | private |
| `rollBuriedCoin(Block block)` | `void` | private |
| `isShovel(Material material)` | `boolean` | private |
| `rollBuriedLoot(Block block)` | `void` | private |
| `rollAncientLoot(Block block)` | `void` | private |
| `drop(Block block, Material mat, int min, int max)` | `void` | private |
| `getExcavationXP(Block block)` | `int` | private |
| `isExcavationBlock(Material m)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `Utils.PlacedBlockTracker` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
