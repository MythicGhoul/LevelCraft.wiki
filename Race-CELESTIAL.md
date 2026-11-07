# Celestial Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Aetherborn · **Internal ID:** `celestial`

## Bonuses

- +10% healing received
- +10% damage vs undead
- 10% less damage from Corrupted mobs
- Blessed Grace critical-health recovery

## Drawback

Arcane Vulnerability: 7% more magic, poison, wither and dragon-breath damage.

## Implementation notes

Healing ×1.10; undead damage ×1.10; corrupted attackers ×0.90; arcane status/damage ×1.07; Blessed Grace has a 120-second cooldown.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
