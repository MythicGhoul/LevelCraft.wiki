# Infernal Race

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Race title:** The Hellborn · **Internal ID:** `infernal`

## Bonuses

- +8% direct attack/spell damage
- 75% less fire/lava damage
- +10% damage to Corrupted mobs

## Drawback

Cursed Blood: healing received reduced by 10%.

## Implementation notes

Direct player-sourced damage ×1.08 (not a universal bow bonus); against corrupted mobs an additional ×1.10; fire and lava damage ×0.25; healing ×0.90.

Racial passives apply through event handlers and attribute refreshes, so some apply only to particular damage causes, biomes, or source types. Race changes are controlled by selection/reset commands and the onboarding system.

**Java source:** `src/RaceSystems/RaceType.java`, `RaceManager.java`, `RacePassiveBonusListener.java`, `RaceSelectionEffects.java`.

[Races overview](Races-Overview) · [Choose a path](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
