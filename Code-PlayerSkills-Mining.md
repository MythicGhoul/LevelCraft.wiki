# Mining — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Mining.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Mining.java` · **Package:** `PlayerSkills` · **Lines:** 631.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onBlockBreak` | `BlockBreakEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RNG` | `Random` | `new Random()` |

## Configuration paths read directly

| Path |
| --- |
| `Mining.Ores.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `canAutoSmeltOre(Material material)` | `boolean` | private |
| `getSmeltedDrop(Material material)` | `Material` | private |
| `getDoubleDropChance(int level)` | `double` | private |
| `onBlockBreak(BlockBreakEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `rollStoneChips(Block block)` | `void` | private |
| `revealNearbyOre(Block origin, Player player, Material originalType)` | `void` | private |
| `mineVein(Block origin, Material veinType, Player player)` | `void` | private |
| `getAdjacent(Block block)` | `List<Block>` | private |
| `isMiningBlock(Material mat)` | `boolean` | private |
| `isAmethystBlock(Material mat)` | `boolean` | private |
| `canVeinMine(Material mat)` | `boolean` | private |
| `isSameOreFamily(Material found, Material original)` | `boolean` | private |
| `getOreFamily(Material mat)` | `String` | private |
| `getMiningXP(Material material)` | `int` | private |
| `drop(Block block, Material mat, int min, int max)` | `void` | private |
| `rollRichOre(Block block)` | `void` | private |
| `rollAncientOre(Block block)` | `void` | private |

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
