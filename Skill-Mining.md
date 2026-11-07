# Mining Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Mining.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Mining XP

Break naturally generated stone and defined ore blocks in Survival. Blocks placed by players are excluded. Some ores auto-smelt or provide connected-vein bonuses.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Stonebreaker |
| 25 | Double Drop Boost |
| 40 | Vein Sense |
| 50 | Ore Mastery |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Stone Chips | 4% chance from natural STONE to find a small hidden material. |
| 10 | Stonebreaker / auto-smelt | +10% Mining XP; 20% chance to auto-smelt supported ores; Haste I for 100 ticks after eligible block break (Haste II at Mining 30+). |
| 15 | Ore Spark | 10% chance on real ore to add bonus XP equal to max(2, 50% of initial XP). |
| 20 | Ore Sense | 8% chance when mining ore to reveal nearby matching ore. |
| 25 | Vein Miner | 30% chance on actual whitelisted ores to mine nearby connected ore; stone expressly excluded. |
| 40 | Rich Vein | 15% chance per real ore to roll extra rich-ore loot. |
| 50 | Ancient Ore Cache | 5% chance per real ore to roll ancient-ore cache loot. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

**Passive double-drop chance:** `min(0.005 × MiningLevel, 0.25)`, or 0.5 percentage points per level with a 25% cap; separate from the level-25 vein-mining perk.

## XP source defaults: `Mining.Ores`

| Source | Configured XP or setting |
| --- | --- |
| Coal | 3,7 |
| Stone | 1,2 |
| Copper | 7,13 |
| Iron | 15,25 |
| Redstone | 10,20 |
| Gold | 15,25 |
| Lapis | 10,15 |
| Diamond | 30,45 |
| Emerald | 50,70 |
| Quartz | 12,22 |
| NetherGold | 18,28 |
| Debris | 100,125 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Mining.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
