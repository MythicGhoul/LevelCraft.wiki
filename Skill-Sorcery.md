# Sorcery Skill Guide

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Sorcery.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## What earns Sorcery XP

Successfully cast learned spells, craft/use legacy rune-related items where enabled, and interact with magic systems.

**Universal progression:** level starts at 1 and caps at 50. XP for the next level is `round(50 × current_level^1.5)`. Effective XP may also include socket, prestige, racial and global-event boosts. Block-resource skill XP is restricted near the world spawn as documented in [Progression](Progression-and-XP).

## Milestone announcements

The source records milestones at **10, 25, 40 and 50** (these are distinct from perk-toggle unlocks):

| Level | Milestone title |
| --- | --- |
| 10 | Mana Spark |
| 25 | Spell Channeler |
| 40 | Arcane Adept |
| 50 | Archmage |

## All unlockable abilities

| Level | Ability | Exact behavior / chance |
| --- | --- | --- |
| 5 | Arcane Flicker | 15% chance after successful wand cast to refund 2–4 mana. |
| 10 | Mana Spark | +10% Sorcery XP from spell casts and legacy rune crafting. |
| 15 | Arcane Economy | 10% chance after successful wand cast to refund 25% of mana paid (minimum 1). |
| 20 | Mana Surge | 10% chance to refund max(3, 25% of mana paid). |
| 25 | Spell Channeler / Efficient Scribing | 12% chance when crafting a valid legacy rune to duplicate the resulting rune. |
| 40 | Arcane Adept / Spell Mastery | +10% scaled spell damage and scaled healing. |
| 50 | Archmage | 10% shorter spell cooldowns and 10% lower mana costs, with mana rounded up. |

**Toggling perks:** most abilities at 5/10/15/20/25/40/50 use per-player toggles (`SkillToggleManager`); missing saved toggle entries default to enabled. Several Crafting and Smithing early unlocks use direct level checks rather than the shared toggle manager, so not every perk obeys the same toggle behavior.

[All 49 spells with base/scaled damage](Spells-Overview) · [Mana formulas](Mana-and-Wands).

## XP source data

`Spell cast XP` behavior is defined primarily by `src/PlayerSkills/Sorcery.java` and its event handling, rather than a dedicated top-level XP table in the supplied config.

**Levels checked by the current skill source:** 5, 10, 15, 20, 25, 40, 50. This code-level list helps spot named milestones that do not map 1:1 to abilities.

## Implementation and related pages

Implementation files: `src/PlayerSkills/Sorcery.java`. The Java source is not included in this documentation repository. The cross-skill framework uses `src/ExpSystem/SkillXPManager.java`, `MilestoneManager.java`, `SkillToggleManager.java`.

[Skills overview](Skills-Overview) · [Leveling and XP](Progression-and-XP)

---

[← Wiki home](Home) · [All pages](All-Pages)
