# Fishing Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Fishing.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Fishing XP

Catch fish and other loot; fish are weighed, rod rarity/gems modify catch systems, and weight influences skill XP.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Steady Cast |
| 25 | Treasure Hook |
| 40 | Deep Waters |
| 50 | Master Angler |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Quick Bite | 10% chance after a catch to repair the fishing rod slightly. |
| 10 | Steady Cast / XP Boost | +10% XP for a weighed fish catch. |
| 15 | Lucky Nibble | 8% chance after catch to award small treasure. |
| 20 | Heavy Catch | 12% chance for a weighed catch to have 1.35× fish weight, increasing fishing XP. |
| 25 | Double Hook | 30% chance on caught fish to drop one extra of the same fish. |
| 40 | Treasure Find | Base 15% post-catch treasure roll, plus fishing-rod gem chance; capped at 75%. |
| 50 | Sunken Relic | Base 5% relic roll plus half of rod-gem treasure bonus; capped at 50%. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source data

`Fish weights and XP formula` behavior is defined primarily by `src/PlayerSkills/Fishing.java` and its event handling, rather than a dedicated top-level XP table in the supplied config.

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Fishing.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
