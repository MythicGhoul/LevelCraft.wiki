# Exploration Skill Guide

## What earns Exploration XP

Travel on foot or mounts, explore biomes, survive fall damage and other tracked activity. Movement thresholds and environmental XP sources apply.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone titles

You receive named milestones at **10, 25, 40 and 50**. These are separate from some earlier ability unlocks:

| Level | Milestone title |
| --- | --- |
| 10 | Trailblazer |
| 25 | Swiftstride |
| 40 | Pathfinder |
| 50 | Wanderer's Instinct |

## Abilities you unlock

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Trail Sustenance | Every 300 blocks travelled by foot or mount, recover up to one hunger and one saturation; does not drop random items. |
| 10 | Trailblazer | +10% Exploration XP from tracked sources. |
| 15 | Fall Protection I | Additional 3.5 percentage points fall-damage reduction above level-based mitigation. |
| 20 | Strider's Pace | 8% chance per 300-block walking threshold to receive Speed I for 100 ticks. |
| 25 | Swiftstride | Adds +0.01 walk speed and additional 5 percentage points of fall reduction. |
| 40 | Pathfinder's Sight | Grants Night Vision when travelling in low light and an additional 7.5 percentage points fall reduction. |
| 50 | Wanderer's Luck | +25% Exploration XP from all tracked sources and another 10 percentage points fall reduction. |

**Perk controls:** Most level 5/10/15/20/25/40/50 abilities can be toggled by the player where supported. Some crafting and smithing perks activate automatically.

**Fall reduction:** basic reduction is `0.0075 × level`, with additional 0.035/0.05/0.075/0.10 from enabled level 15/25/40/50 perks, capped at **60%** overall. Travel no longer awards random junk from Trail Sustenance.

## Earning XP

`Travel and exploration XP` behavior is defined primarily by `src/PlayerSkills/Exploration.java` and its event handling, rather than a dedicated top-level XP table in the supplied config.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
