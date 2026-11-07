# Woodcutting Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Woodcutting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Woodcutting XP

Break natural log or Nether stem materials. Player-placed logs do not award skill XP.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Efficient Cuts |
| 25 | Tree Feller |
| 40 | Resin Extraction |
| 50 | Ancient Bark |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Kindling | 10% chance per natural log for 1–3 sticks or 1 charcoal. |
| 10 | Efficient Cuts | +10% Woodcutting XP from natural logs. |
| 15 | Sap Finder | 8% chance for forest byproducts: sapling, apple, honeycomb, glow berries or cocoa beans. |
| 20 | Clean Cut | 12% chance to break an additional adjacent log until the level-25 milestone is unlocked. |
| 25 | Tree Feller | 20% chance to automatically fell a connected tree above the original log. |
| 40 | Resin Extraction | 15% chance to roll resin-themed bonus loot. |
| 50 | Ancient Bark | 5% chance to roll rare ancient wood loot. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source defaults: `Woodcutting.Exp`

| Source | Configured XP or setting |
| --- | --- |
| Exp | 20 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Woodcutting.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
