# Smithing — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Smithing.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Smithing.java` · **Package:** `PlayerSkills` · **Lines:** 416.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSmelt` | `FurnaceExtractEvent` |
| `onSmithingCraft` | `CraftItemEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `RNG` | `Random` | `new Random()` |

## Configuration paths read directly

| Path |
| --- |
| `Smithing.Exp.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSmelt(FurnaceExtractEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `onSmithingCraft(CraftItemEvent event)` | `void` | public |
| `isLowTierSmeltedMaterial(Material mat)` | `boolean` | private |
| `isToolArmorOrMetalwork(Material mat)` | `boolean` | private |
| `rollHotMetalCraftReward(Player player)` | `void` | private |
| `getCraftedAmount(CraftItemEvent event, ItemStack result)` | `int` | private |
| `getCraftedSmithingXP(Material mat)` | `int` | private |
| `getXPValue(Material mat)` | `int` | private |
| `rollForgeSparks(Player player)` | `void` | private |
| `rollMasterSmithReward(Player player)` | `void` | private |
| `give(Player player, Material mat, int min, int max)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.LevelCraftRepairListener` |
| `Quests.QuestType` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
