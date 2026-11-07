# Smithing Skill Guide

## What earns Smithing XP

Extract smelted items and use supported smithing/crafting interactions; item amounts and recipes affect XP.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone titles

You receive named milestones at **10, 25, 40 and 50**. These are separate from some earlier ability unlocks:

| Level | Milestone title |
| --- | --- |
| 10 | Apprentice Forger |
| 25 | Refined Craft |
| 40 | Master Smith |
| 50 | Legendary Forger |

## Abilities you unlock

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Warm Forge | 10% chance per eligible furnace extraction to add at least one bonus Smithing XP per extracted item. |
| 10 | Tempered Hands | +10% Smithing XP from applicable smelting and crafting. |
| 15 | Coal Saver | 8% chance to return 1 coal after eligible furnace extraction. |
| 20 | Hot Metal | 6% chance to produce an extra eligible low-tier smelted item. |
| 25 | Efficient Smelting | 20% chance to produce an extra finished item after eligible furnace extraction. |
| 40 | Forge Sparks | 15% chance after eligible furnace extraction for additional resource loot. |
| 50 | Master Smith | 5% chance for master smith bonus loot. |

**Perk controls:** Most level 5/10/15/20/25/40/50 abilities can be toggled by the player where supported. Some crafting and smithing perks activate automatically.

## Earning XP

`Smithing.Exp` behavior is defined primarily by `src/PlayerSkills/Smithing.java` and its event handling, rather than a dedicated top-level XP table in the supplied config.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
