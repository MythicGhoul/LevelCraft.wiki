# Beastkin Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Wildblood · **Internal ID:** `beastkin`

## Bonuses

- +10% Hunting XP
- +5% movement speed
- 25% less fall damage
- Slow regeneration while well fed

## Drawback

Ravenous: hunger drains 15% faster.

## Implementation notes

Fall damage ×0.75; passive hunger handler has a 15% chance to consume one additional food point; regen task ticks periodically.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
