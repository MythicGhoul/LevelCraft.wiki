# Crafting Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Crafting.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Crafting XP

Craft eligible recipes and equipment; XP depends on item material category and quantity. Duplicate reward loops are blocked by safety filters.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Crafter's Touch |
| 25 | Refined Assembly |
| 40 | Artisan Hands |
| 50 | Master Artisan |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Careful Hands Lite | 6% chance to refund one eligible ingredient after crafting. |
| 10 | Crafter's Touch / Efficient Hands | +10% Crafting XP from eligible recipes. |
| 15 | Neat Crafting | 12% chance after eligible weapon/tool/armor craft to gain bonus Crafting XP equal to at least 3 or 50% of recipe XP. |
| 20 | Fine Assembly | 8% chance when crafting a rarity item to receive useful crafting components. |
| 25 | Careful Assembly | 20% chance to refund an eligible recipe ingredient. |
| 40 | Artisan's Touch | 8% chance to duplicate a crafted result when duplication protection allows it. |
| 50 | Masterwork | 3% chance on valid craft for a special reward, subject to cooldown. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

## XP source defaults: `Crafting-EXP`

| Source | Configured XP or setting |
| --- | --- |
| Leather | 10 |
| Wood | 15 |
| Stone | 25 |
| Iron | 50 |
| Diamond | 75 |
| Netherite | 150 |

## Implementation and related pages

Implementation files: `src/PlayerSkills/Crafting.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
