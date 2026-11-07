# Excavation Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Excavation.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Excavation XP

Dig naturally generated sand, dirt, gravel and other configured materials in Survival with eligible tools.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Digger |
| 25 | Relic Finder |
| 40 | Buried Secrets |
| 50 | Ancient Excavator |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Pebble Finds | 8% chance per eligible natural diggable block for flint/clay/bone meal/sticks/coal. |
| 10 | Digger | +10% Excavation XP. |
| 15 | Soft Hands | 10% chance to cancel shovel durability loss during eligible play. |
| 20 | Buried Coin | 6% chance per dig to find gold/iron nuggets, emeralds or name tags. |
| 25 | Soft Ground | 30% chance to duplicate standard block drops for eligible excavations. |
| 40 | Buried Finds | 15% chance for bonus gunpowder/clay/bones/coal. |
| 50 | Ancient Relics | 5% chance to roll ancient loot, including nuggets. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source defaults: `Excavation.Blocks`

| Source | Configured XP or setting |
| --- | --- |
| DIRT | 3,6 |
| GRASS_BLOCK | 3,6 |
| COARSE_DIRT | 4,7 |
| PODZOL | 4,7 |
| SAND | 5,9 |
| RED_SAND | 5,9 |
| GRAVEL | 6,10 |
| CLAY | 7,12 |
| SOUL_SAND | 8,14 |
| SOUL_SOIL | 8,14 |
| SUSPICIOUS_SAND | 15,25 |
| SUSPICIOUS_GRAVEL | 15,25 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Excavation.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
