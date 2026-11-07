# Elf Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Arcane-Born · **Internal ID:** `elf`

## Bonuses

- +10% Sorcery XP
- +8% projectile damage
- +10% movement speed while in forest biomes

## Drawback

Frail Form: maximum health reduced by 5%.

## Implementation notes

Projectile damage ×1.08 on hit; speed bonus conditional on forest biome; max health modifier applies during attribute refresh.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
