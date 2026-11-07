# Six Playable Races

*[Races](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Races define passive bonuses **and** a permanent drawback. The choices below come from the `RaceType` enum in this source archive.

| Race | Title | Bonuses | Drawback |
| --- | --- | --- | --- |
| [Human](Race-HUMAN) | The Adaptable | +5% all Skill XP; +3% healing received | Mortal Frailty: 5% more damage from LevelCraft bosses. |
| [Elf](Race-ELF) | The Arcane-Born | +10% Sorcery XP; +8% projectile damage; +10% movement speed while in forest biomes | Frail Form: maximum health reduced by 5%. |
| [Dwarf](Race-DWARF) | The Stoneborn | +10% Mining XP; +10% Smithing XP; +10% knockback resistance; 5% chance to duplicate ore drops; Stoneblood when critically injured | Short Stride: movement speed reduced by 5%. |
| [Beastkin](Race-BEASTKIN) | The Wildblood | +10% Hunting XP; +5% movement speed; 25% less fall damage; Slow regeneration while well fed | Ravenous: hunger drains 15% faster. |
| [Infernal](Race-INFERNAL) | The Hellborn | +8% direct attack/spell damage; 75% less fire/lava damage; +10% damage to Corrupted mobs | Cursed Blood: healing received reduced by 10%. |
| [Celestial](Race-CELESTIAL) | The Aetherborn | +10% healing received; +10% damage vs undead; 10% less damage from Corrupted mobs; Blessed Grace critical-health recovery | Arcane Vulnerability: 7% more magic, poison, wither and dragon-breath damage. |

**How race selection works:** the onboarding hall or race selection interface asks for a confirmed choice; server operators can reset or assign a race. Bonuses are applied by `RaceManager` and `RacePassiveBonusListener` including health, combat, healing, biome movement and passive triggers.

[Path choices](Paths-Overview) · [First join](First-Join-and-Starter-Kit)

---

[← Wiki home](Home) · [All pages](All-Pages)
