# Human Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Adaptable · **Internal ID:** `human`

## Bonuses

- +5% all Skill XP
- +3% healing received

## Drawback

Mortal Frailty: 5% more damage from LevelCraft bosses.

## Implementation notes

General-purpose XP multiplier; healing received ×1.03; LevelCraft boss-origin hit ×1.05.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
