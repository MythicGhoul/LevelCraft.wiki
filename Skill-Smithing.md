# Smithing Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Smithing.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Smithing XP

Extract smelted items and use supported smithing/crafting interactions; item amounts and recipes affect XP.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Apprentice Forger |
| 25 | Refined Craft |
| 40 | Master Smith |
| 50 | Legendary Forger |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Warm Forge | 10% chance per eligible furnace extraction to add at least one bonus Smithing XP per extracted item. |
| 10 | Tempered Hands | +10% Smithing XP from applicable smelting and crafting. |
| 15 | Coal Saver | 8% chance to return 1 coal after eligible furnace extraction. |
| 20 | Hot Metal | 6% chance to produce an extra eligible low-tier smelted item. |
| 25 | Efficient Smelting | 20% chance to produce an extra finished item after eligible furnace extraction. |
| 40 | Forge Sparks | 15% chance after eligible furnace extraction for additional resource loot. |
| 50 | Master Smith | 5% chance for master smith bonus loot. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source data

`Smithing.Exp` behavior is defined primarily by `src/PlayerSkills/Smithing.java` and its event handling, rather than a dedicated top-level XP table in the supplied config.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Smithing.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
