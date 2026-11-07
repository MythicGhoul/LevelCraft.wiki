# Farming Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Farming.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Farming XP

Harvest configured crops, plant, breed/feed/shear animals and perform other enabled farming activities. Some crop planting is level-gated.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Green Thumb |
| 25 | Regrowth |
| 40 | Golden Harvest |
| 50 | Mega Crop |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Seed Saver | 8% chance during eligible planting to refund extra seed material. |
| 10 | Green Thumb | +10% Farming XP for eligible harvests; also used by other harvest-processing paths. |
| 15 | Healthy Soil | 8% chance during eligible planting for bonus planting-related rewards. |
| 20 | Farmer's Touch | 12% chance to replant harvested crops before the level-25 milestone is unlocked. |
| 25 | Harvest Burst / Regrowth | 30% chance to harvest nearby crops; automatic replant of original eligible crop. |
| 40 | Bountiful Harvest | 15% chance to roll additional produce. |
| 50 | Blessed Yield | 5% chance to roll enhanced harvest rewards. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source defaults: `Farming.Crops`

| Source | Configured XP or setting |
| --- | --- |
| WHEAT | 5,10 |
| CARROTS | 6,12 |
| POTATOES | 6,12 |
| BEETROOTS | 7,13 |
| PUMPKIN | 10,16 |
| MELON | 10,16 |
| SWEET_BERRIES | 8,14 |
| COCOA | 10,18 |
| NETHER_WART | 12,20 |
| BAMBOO | 8,14 |
| SUGAR_CANE | 6,12 |
| CACTUS | 6,12 |
| GLOW_BERRIES | 12,20 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Farming.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
