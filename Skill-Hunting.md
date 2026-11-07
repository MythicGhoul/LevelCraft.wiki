# Hunting Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Hunting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Hunting XP

Kill configured passive animals; reward XP increases with the animal’s LevelCraft mob level.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Tracker |
| 25 | Predator |
| 40 | Trophy Hunter |
| 50 | Apex Hunter |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Clean Skinning | 15% chance after killing supported passive mob to add hide/wool/feather/meat loot. |
| 10 | Keen Eye | +10% Hunting XP. |
| 15 | Tracking Instinct | 15% chance on passive-mob kill to grant Speed I for 80 ticks. |
| 20 | Butcher's Cut | 12% chance to award extra meat for supported animals. |
| 25 | Clean Kill | 30% chance to duplicate each valid original animal drop. |
| 40 | Game Forager | 15% chance for bonus hunting materials. |
| 50 | Hunter's Cache | 5% chance for special species-dependent hunting cache. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source defaults: `Hunting.Passive-Mobs`

| Source | Configured XP or setting |
| --- | --- |
| CHICKEN | 3,6 |
| RABBIT | 4,8 |
| SHEEP | 5,10 |
| PIG | 5,10 |
| COW | 6,12 |
| HORSE | 8,14 |
| DONKEY | 8,14 |
| LLAMA | 9,15 |
| MUSHROOM_COW | 10,16 |
| VILLAGER | 12,18 |
| CAMEL | 10,16 |
| STRIDER | 8,14 |
| PARROT | 12,20 |
| FOX | 10,18 |
| PANDA | 14,22 |
| TURTLE | 6,12 |
| AXOLOTL | 8,14 |
| GLOW_SQUID | 6,10 |
| SALMON | 4,8 |
| COD | 3,6 |
| PUFFERFISH | 5,9 |
| TROPICAL_FISH | 4,8 |
| SQUID | 5,9 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Hunting.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
