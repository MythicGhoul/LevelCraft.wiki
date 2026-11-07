# Dwarf Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Stoneborn · **Internal ID:** `dwarf`

## Bonuses

- +10% Mining XP
- +10% Smithing XP
- +10% knockback resistance
- 5% chance to duplicate ore drops
- Stoneblood when critically injured

## Drawback

Short Stride: movement speed reduced by 5%.

## Implementation notes

Stoneblood has a 90-second cooldown in the passive listener; ore doubling is conditional on relevant source event and rolls.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
