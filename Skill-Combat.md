# Combat Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Combat.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Combat XP

Defeat supported hostile mobs; PvP gives separate configured XP; health/damage scale with Combat level. Passive gem drops also roll on kills.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Battle Instinct |
| 25 | Executioner |
| 40 | Warborn |
| 50 | Champion of Combat |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Adrenaline Rush | 12% trigger after an eligible hostile-mob kill; grants Speed I for 80 ticks (4 seconds). |
| 10 | Battle Hardened | +10% Combat experience on qualified hostile mob kills. |
| 15 | Crushing Blow | 8% chance to apply Weakness I for 80 ticks to a non-player enemy. |
| 20 | Last Stand | When a hit would leave the player at or below 30% max health, grant Resistance I for 120 ticks and Regeneration I for 80 ticks, subject to internal cooldown. |
| 25 | Battle Momentum | 12% chance after mob kill to gain Strength I for 100 ticks. |
| 40 | Bloodthirst | 15% chance per eligible kill to restore up to 4 health, capped by missing health. |
| 50 | Executioner | 5% chance per kill for bonus loot: 70% soul fragment, otherwise 1–3 gold ingots. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

**Additional combat scaling:** Combat health scales toward approximately 350 health by level 50. There are separate melee/unarmed, weapon-rarity, Power Level and PvP checks; see [Combat and Mob Scaling](Combat-and-Mob-Scaling).

## XP source defaults: `Combat.Hostile-Mobs`

| Source | Configured XP or setting |
| --- | --- |
| ZOMBIE | 10,15 |
| HUSK | 12,17 |
| DROWNED | 12,18 |
| SLIME | 8,14 |
| SKELETON | 14,20 |
| STRAY | 14,22 |
| SPIDER | 10,16 |
| CAVE_SPIDER | 14,20 |
| CREEPER | 16,24 |
| ENDERMAN | 5,10 |
| WITCH | 28,40 |
| PHANTOM | 22,32 |
| BLAZE | 30,40 |
| MAGMA_CUBE | 20,35 |
| GHAST | 30,45 |
| HOGLIN | 28,40 |
| ZOGLIN | 35,50 |
| PIGLIN | 18,30 |
| PIGLIN_BRUTE | 35,55 |
| WITHER_SKELETON | 40,60 |
| EVOKER | 45,65 |
| PILLAGER | 45,65 |
| VINDICATOR | 40,60 |
| RAVAGER | 50,70 |
| GUARDIAN | 30,45 |
| ELDER_GUARDIAN | 80,120 |
| SHULKER | 35,50 |
| WARDEN | 500,750 |
| ENDER_DRAGON | 300,500 |
| WITHER | 250,400 |

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Combat.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
