# Woodcutting — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Woodcutting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Woodcutting.java` · **Package:** `PlayerSkills` · **Lines:** 370.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onWoodcut` | `BlockBreakEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Woodcutting.Exp` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onWoodcut(BlockBreakEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `isLog(Material mat)` | `boolean` | private |
| `isNaturalLog(Block block)` | `boolean` | private |
| `isLeaf(Material mat)` | `boolean` | private |
| `randomRange(int min, int max)` | `int` | private |
| `getWoodcuttingXP(Material material)` | `int` | private |
| `rollKindling(Block block)` | `void` | private |
| `rollSapFinder(Block block)` | `void` | private |
| `breakOneNearbyLog(Block start, Player player)` | `void` | private |
| `fellTree(Block start, Player player)` | `void` | private |
| `getAdjacent(Block block)` | `List<Block>` | private |
| `rollResinLoot(Block block)` | `void` | private |
| `rollAncientLoot(Block block)` | `void` | private |
| `drop(Block block, Material mat, int min, int max)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.MilestoneManager` |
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
