# Corruption Levels 1–10 and Upgrade Requirements

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml / CorruptionLevelTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Levels increase the strength and hazard of a corruption core; special visuals, mobs, guardian strength and world influence depend on its tier. The highest configured tier is level 10.

| Core level | Name | Level definition / default |
| --- | --- | --- |
| 1 | Tainted | Name: Tainted, Spread-Chance: 0.08, Max-Chunks: 15, Mob-Health-Multiplier: 1.15, Mob-Damage-Multiplier: 1.1, Guardian-Health: 120.0, Guardian-Damage-Multiplier: 1.15, Core-Debuff-Radius: 14, Particle-Multiplier: 0.75 |
| 2 | Blighted | Name: Blighted, Spread-Chance: 0.11, Max-Chunks: 25, Mob-Health-Multiplier: 1.3, Mob-Damage-Multiplier: 1.2, Guardian-Health: 180.0, Guardian-Damage-Multiplier: 1.3, Core-Debuff-Radius: 20, Particle-Multiplier: 1.0 |
| 3 | Infested | Name: Infested, Spread-Chance: 0.15, Max-Chunks: 40, Mob-Health-Multiplier: 1.5, Mob-Damage-Multiplier: 1.35, Guardian-Health: 270.0, Guardian-Damage-Multiplier: 1.5, Core-Debuff-Radius: 28, Particle-Multiplier: 1.25 |
| 4 | Void-Scarred | Name: Ruptured, Spread-Chance: 0.2, Max-Chunks: 60, Mob-Health-Multiplier: 1.8, Mob-Damage-Multiplier: 1.6, Guardian-Health: 400.0, Guardian-Damage-Multiplier: 1.75, Core-Debuff-Radius: 36, Particle-Multiplier: 1.5 |
| 5 | Nightfallen | Name: Cataclysmic, Spread-Chance: 0.26, Max-Chunks: 85, Mob-Health-Multiplier: 2.25, Mob-Damage-Multiplier: 2.0, Guardian-Health: 600.0, Guardian-Damage-Multiplier: 2.1, Core-Debuff-Radius: 46, Particle-Multiplier: 1.8 |
| 6 | Withered | Name: Voidscarred, Spread-Chance: 0.31, Max-Chunks: 115, Mob-Health-Multiplier: 2.75, Mob-Damage-Multiplier: 2.3, Guardian-Health: 850.0, Guardian-Damage-Multiplier: 2.4, Core-Debuff-Radius: 56, Particle-Multiplier: 2.05 |
| 7 | Hollowed | Name: Abyssal, Spread-Chance: 0.36, Max-Chunks: 150, Mob-Health-Multiplier: 3.35, Mob-Damage-Multiplier: 2.65, Guardian-Health: 1200.0, Guardian-Damage-Multiplier: 2.75, Core-Debuff-Radius: 66, Particle-Multiplier: 2.3 |
| 8 | Cursed | Name: World-Eater, Spread-Chance: 0.41, Max-Chunks: 190, Mob-Health-Multiplier: 4.05, Mob-Damage-Multiplier: 3.0, Guardian-Health: 1600.0, Guardian-Damage-Multiplier: 3.1, Core-Debuff-Radius: 76, Particle-Multiplier: 2.55 |
| 9 | Eldritch | Name: Oblivion, Spread-Chance: 0.46, Max-Chunks: 235, Mob-Health-Multiplier: 4.85, Mob-Damage-Multiplier: 3.4, Guardian-Health: 2150.0, Guardian-Damage-Multiplier: 3.5, Core-Debuff-Radius: 88, Particle-Multiplier: 2.8 |
| 10 | Abyssal | Name: Void Ascendant, Spread-Chance: 0.52, Max-Chunks: 300, Mob-Health-Multiplier: 5.75, Mob-Damage-Multiplier: 3.85, Guardian-Health: 3000.0, Guardian-Damage-Multiplier: 4.0, Core-Debuff-Radius: 100, Particle-Multiplier: 3.1 |

## Full level-related settings

| Setting | Default |
| --- | --- |
| Core.Material | CRYING_OBSIDIAN |
| Core.Start-Radius-Chunks | 1 |
| Core.Levels.1.Name | Tainted |
| Core.Levels.1.Spread-Chance | 0.08 |
| Core.Levels.1.Max-Chunks | 15 |
| Core.Levels.1.Mob-Health-Multiplier | 1.15 |
| Core.Levels.1.Mob-Damage-Multiplier | 1.1 |
| Core.Levels.1.Guardian-Health | 120.0 |
| Core.Levels.1.Guardian-Damage-Multiplier | 1.15 |
| Core.Levels.1.Core-Debuff-Radius | 14 |
| Core.Levels.1.Particle-Multiplier | 0.75 |
| Core.Levels.2.Name | Blighted |
| Core.Levels.2.Spread-Chance | 0.11 |
| Core.Levels.2.Max-Chunks | 25 |
| Core.Levels.2.Mob-Health-Multiplier | 1.3 |
| Core.Levels.2.Mob-Damage-Multiplier | 1.2 |
| Core.Levels.2.Guardian-Health | 180.0 |
| Core.Levels.2.Guardian-Damage-Multiplier | 1.3 |
| Core.Levels.2.Core-Debuff-Radius | 20 |
| Core.Levels.2.Particle-Multiplier | 1.0 |
| Core.Levels.3.Name | Infested |
| Core.Levels.3.Spread-Chance | 0.15 |
| Core.Levels.3.Max-Chunks | 40 |
| Core.Levels.3.Mob-Health-Multiplier | 1.5 |
| Core.Levels.3.Mob-Damage-Multiplier | 1.35 |
| Core.Levels.3.Guardian-Health | 270.0 |
| Core.Levels.3.Guardian-Damage-Multiplier | 1.5 |
| Core.Levels.3.Core-Debuff-Radius | 28 |
| Core.Levels.3.Particle-Multiplier | 1.25 |
| Core.Levels.4.Name | Ruptured |
| Core.Levels.4.Spread-Chance | 0.2 |
| Core.Levels.4.Max-Chunks | 60 |
| Core.Levels.4.Mob-Health-Multiplier | 1.8 |
| Core.Levels.4.Mob-Damage-Multiplier | 1.6 |
| Core.Levels.4.Guardian-Health | 400.0 |
| Core.Levels.4.Guardian-Damage-Multiplier | 1.75 |
| Core.Levels.4.Core-Debuff-Radius | 36 |
| Core.Levels.4.Particle-Multiplier | 1.5 |
| Core.Levels.5.Name | Cataclysmic |
| Core.Levels.5.Spread-Chance | 0.26 |
| Core.Levels.5.Max-Chunks | 85 |
| Core.Levels.5.Mob-Health-Multiplier | 2.25 |
| Core.Levels.5.Mob-Damage-Multiplier | 2.0 |
| Core.Levels.5.Guardian-Health | 600.0 |
| Core.Levels.5.Guardian-Damage-Multiplier | 2.1 |
| Core.Levels.5.Core-Debuff-Radius | 46 |
| Core.Levels.5.Particle-Multiplier | 1.8 |
| Core.Levels.6.Name | Voidscarred |
| Core.Levels.6.Spread-Chance | 0.31 |
| Core.Levels.6.Max-Chunks | 115 |
| Core.Levels.6.Mob-Health-Multiplier | 2.75 |
| Core.Levels.6.Mob-Damage-Multiplier | 2.3 |
| Core.Levels.6.Guardian-Health | 850.0 |
| Core.Levels.6.Guardian-Damage-Multiplier | 2.4 |
| Core.Levels.6.Core-Debuff-Radius | 56 |
| Core.Levels.6.Particle-Multiplier | 2.05 |
| Core.Levels.7.Name | Abyssal |
| Core.Levels.7.Spread-Chance | 0.36 |
| Core.Levels.7.Max-Chunks | 150 |
| Core.Levels.7.Mob-Health-Multiplier | 3.35 |
| Core.Levels.7.Mob-Damage-Multiplier | 2.65 |
| Core.Levels.7.Guardian-Health | 1200.0 |
| Core.Levels.7.Guardian-Damage-Multiplier | 2.75 |
| Core.Levels.7.Core-Debuff-Radius | 66 |
| Core.Levels.7.Particle-Multiplier | 2.3 |
| Core.Levels.8.Name | World-Eater |
| Core.Levels.8.Spread-Chance | 0.41 |
| Core.Levels.8.Max-Chunks | 190 |
| Core.Levels.8.Mob-Health-Multiplier | 4.05 |
| Core.Levels.8.Mob-Damage-Multiplier | 3.0 |
| Core.Levels.8.Guardian-Health | 1600.0 |
| Core.Levels.8.Guardian-Damage-Multiplier | 3.1 |
| Core.Levels.8.Core-Debuff-Radius | 76 |
| Core.Levels.8.Particle-Multiplier | 2.55 |
| Core.Levels.9.Name | Oblivion |
| Core.Levels.9.Spread-Chance | 0.46 |
| Core.Levels.9.Max-Chunks | 235 |
| Core.Levels.9.Mob-Health-Multiplier | 4.85 |
| Core.Levels.9.Mob-Damage-Multiplier | 3.4 |
| Core.Levels.9.Guardian-Health | 2150.0 |
| Core.Levels.9.Guardian-Damage-Multiplier | 3.5 |
| Core.Levels.9.Core-Debuff-Radius | 88 |
| Core.Levels.9.Particle-Multiplier | 2.8 |
| Core.Levels.10.Name | Void Ascendant |
| Core.Levels.10.Spread-Chance | 0.52 |
| Core.Levels.10.Max-Chunks | 300 |
| Core.Levels.10.Mob-Health-Multiplier | 5.75 |
| Core.Levels.10.Mob-Damage-Multiplier | 3.85 |
| Core.Levels.10.Guardian-Health | 3000.0 |
| Core.Levels.10.Guardian-Damage-Multiplier | 4.0 |
| Core.Levels.10.Core-Debuff-Radius | 100 |
| Core.Levels.10.Particle-Multiplier | 3.1 |
| Core.Level-Up.Enabled | Yes |
| Core.Level-Up.Check-Interval-Seconds | 300 |
| Core.Level-Up.Requirements.2.Required-Chunks | 10 |
| Core.Level-Up.Requirements.2.Required-Minutes-Alive | 180 |
| Core.Level-Up.Requirements.3.Required-Chunks | 20 |
| Core.Level-Up.Requirements.3.Required-Minutes-Alive | 360 |
| Core.Level-Up.Requirements.4.Required-Chunks | 35 |
| Core.Level-Up.Requirements.4.Required-Minutes-Alive | 720 |
| Core.Level-Up.Requirements.5.Required-Chunks | 50 |
| Core.Level-Up.Requirements.5.Required-Minutes-Alive | 960 |
| Core.Level-Up.Requirements.6.Required-Chunks | 70 |
| Core.Level-Up.Requirements.6.Required-Minutes-Alive | 1440 |
| Core.Level-Up.Requirements.7.Required-Chunks | 95 |
| Core.Level-Up.Requirements.7.Required-Minutes-Alive | 2160 |
| Core.Level-Up.Requirements.8.Required-Chunks | 125 |
| Core.Level-Up.Requirements.8.Required-Minutes-Alive | 2880 |
| Core.Level-Up.Requirements.9.Required-Chunks | 165 |
| Core.Level-Up.Requirements.9.Required-Minutes-Alive | 4320 |
| Core.Level-Up.Requirements.10.Required-Chunks | 215 |
| Core.Level-Up.Requirements.10.Required-Minutes-Alive | 6000 |
| Spread.Enabled | Yes |
| Spread.Interval-Seconds | 600 |
| Spread.Chance | 0.12 |
| Spread.Max-Chunks-Per-Corruption | 300 |

[All corruption mechanics](Corruption)

---

[← Wiki home](Home) · [All pages](All-Pages)
