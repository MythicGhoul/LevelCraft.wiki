# World Corruption, Cores, Guardians, Spreading and Hive

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `Corruption/* / config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Corruption creates dangerous world regions centered on a protected **Corruption Core**. The system can form core locations, spread across nearby chunks, transform terrain, spawn special mobs and guardians, trigger hive-level events and allow players to cleanse affected regions.

## Complete shipped Corruption defaults

| Configuration key | Shipped value |
| --- | --- |
| Enabled | Yes |
| Hive-Mind.Enabled | No |
| Hive-Mind.Recalculate-Seconds | 5 |
| Hive-Mind.Announce-Stage-Changes | Yes |
| Hive-Mind.Core-Power.1 | 1 |
| Hive-Mind.Core-Power.2 | 2 |
| Hive-Mind.Core-Power.3 | 3 |
| Hive-Mind.Core-Power.4 | 5 |
| Hive-Mind.Core-Power.5 | 8 |
| Hive-Mind.Core-Power.6 | 12 |
| Hive-Mind.Core-Power.7 | 18 |
| Hive-Mind.Core-Power.8 | 26 |
| Hive-Mind.Core-Power.9 | 36 |
| Hive-Mind.Core-Power.10 | 50 |
| Hive-Mind.Boss-Bar.Enabled | No |
| Hive-Mind.Global-Mobs.Enabled | Yes |
| Hive-Mind.Global-Mobs.Allow-Spawner-Mutations | No |
| Hive-Mind.Global-Mobs.Prevent-Sunlight-Burn | Yes |
| Hive-Mind.Global-Mobs.Remove-When-Far-Away | Yes |
| Hive-Mind.Global-Mobs.Mutation-Effects | Yes |
| Hive-Mind.Global-Mobs.Max-Level | 450 |
| Hive-Mind.Global-Mobs.Max-Health-Cap | 15000.0 |
| Hive-Mind.Global-Mobs.Prefixes | List of 6 items: Hive-Touched, Hivebound, Worldblighted, Echo-Touched, Awakened, Hive-Born |
| Hive-Mind.Storms.Enabled | No |
| Hive-Mind.Storms.Minimum-Stage | BLIGHTED |
| Hive-Mind.Storms.Check-Interval-Seconds | 120 |
| Hive-Mind.Storms.Global-Announcement | Yes |
| Hive-Mind.Storms.Announce-Coordinates | Yes |
| Hive-Mind.Storms.Local-Weather | Yes |
| Hive-Mind.Storms.Particle-Effects | Yes |
| Hive-Mind.Storms.Player-Debuffs | Yes |
| Hive-Mind.Storms.Atmosphere-Pulse-Seconds | 10 |
| Hive-Mind.Storms.Spawn-Protection-Radius | 200 |
| Hive-Mind.Storms.Allowed-Worlds | List of 0 items: None |
| Hive-Mind.Storms.Stormborn-Mobs.Enabled | Yes |
| Hive-Mind.Storms.Stormborn-Mobs.Prefix | Stormborn |
| Hive-Mind.Storms.Stormborn-Mobs.Types | List of 5 items: ZOMBIE, SKELETON, SPIDER, HUSK, STRAY |
| Hive-Mind.Stages.PURE.Threshold | 0 |
| Hive-Mind.Stages.PURE.Global-Mob-Mutation-Chance | 0.0 |
| Hive-Mind.Stages.PURE.Global-Mob-Health-Multiplier | 1.0 |
| Hive-Mind.Stages.PURE.Global-Mob-Damage-Multiplier | 1.0 |
| Hive-Mind.Stages.PURE.Global-Mob-Level-Boost | 0 |
| Hive-Mind.Stages.PURE.Outbreak-Chance-Multiplier | 1.0 |
| Hive-Mind.Stages.PURE.Storm-Chance-Per-Check | 0.0 |
| Hive-Mind.Stages.PURE.Storm-Max-Active | 0 |
| Hive-Mind.Stages.TAINTED.Threshold | 1 |
| Hive-Mind.Stages.TAINTED.Global-Mob-Mutation-Chance | 0.02 |
| Hive-Mind.Stages.TAINTED.Global-Mob-Health-Multiplier | 1.04 |
| Hive-Mind.Stages.TAINTED.Global-Mob-Damage-Multiplier | 1.03 |
| Hive-Mind.Stages.TAINTED.Global-Mob-Level-Boost | 2 |
| Hive-Mind.Stages.TAINTED.Outbreak-Chance-Multiplier | 1.05 |
| Hive-Mind.Stages.TAINTED.Storm-Chance-Per-Check | 0.0 |
| Hive-Mind.Stages.TAINTED.Storm-Max-Active | 0 |
| Hive-Mind.Stages.DISTURBED.Threshold | 12 |
| Hive-Mind.Stages.DISTURBED.Global-Mob-Mutation-Chance | 0.05 |
| Hive-Mind.Stages.DISTURBED.Global-Mob-Health-Multiplier | 1.08 |
| Hive-Mind.Stages.DISTURBED.Global-Mob-Damage-Multiplier | 1.06 |
| Hive-Mind.Stages.DISTURBED.Global-Mob-Level-Boost | 4 |
| Hive-Mind.Stages.DISTURBED.Outbreak-Chance-Multiplier | 1.1 |
| Hive-Mind.Stages.DISTURBED.Storm-Chance-Per-Check | 0.0 |
| Hive-Mind.Stages.DISTURBED.Storm-Max-Active | 0 |
| Hive-Mind.Stages.CORRUPTED.Threshold | 30 |
| Hive-Mind.Stages.CORRUPTED.Global-Mob-Mutation-Chance | 0.1 |
| Hive-Mind.Stages.CORRUPTED.Global-Mob-Health-Multiplier | 1.15 |
| Hive-Mind.Stages.CORRUPTED.Global-Mob-Damage-Multiplier | 1.1 |
| Hive-Mind.Stages.CORRUPTED.Global-Mob-Level-Boost | 7 |
| Hive-Mind.Stages.CORRUPTED.Outbreak-Chance-Multiplier | 1.2 |
| Hive-Mind.Stages.CORRUPTED.Storm-Chance-Per-Check | 0.0 |
| Hive-Mind.Stages.CORRUPTED.Storm-Max-Active | 0 |
| Hive-Mind.Stages.BLIGHTED.Threshold | 50 |
| Hive-Mind.Stages.BLIGHTED.Global-Mob-Mutation-Chance | 0.18 |
| Hive-Mind.Stages.BLIGHTED.Global-Mob-Health-Multiplier | 1.25 |
| Hive-Mind.Stages.BLIGHTED.Global-Mob-Damage-Multiplier | 1.16 |
| Hive-Mind.Stages.BLIGHTED.Global-Mob-Level-Boost | 12 |
| Hive-Mind.Stages.BLIGHTED.Outbreak-Chance-Multiplier | 1.35 |
| Hive-Mind.Stages.BLIGHTED.Storm-Chance-Per-Check | 0.03 |
| Hive-Mind.Stages.BLIGHTED.Storm-Radius | 80 |
| Hive-Mind.Stages.BLIGHTED.Storm-Duration-Seconds | 90 |
| Hive-Mind.Stages.BLIGHTED.Storm-Max-Active | 1 |
| Hive-Mind.Stages.BLIGHTED.Storm-Min-Gap-Seconds | 900 |
| Hive-Mind.Stages.BLIGHTED.Storm-Mob-Pulse-Seconds | 30 |
| Hive-Mind.Stages.BLIGHTED.Storm-Mobs-Per-Pulse | 1 |
| Hive-Mind.Stages.BLIGHTED.Storm-Max-Mobs | 6 |
| Hive-Mind.Stages.BLIGHTED.Storm-Mob-Extra-Level-Boost | 4 |
| Hive-Mind.Stages.BLIGHTED.Storm-Mob-Health-Multiplier | 1.1 |
| Hive-Mind.Stages.BLIGHTED.Storm-Mob-Damage-Multiplier | 1.0 |
| Hive-Mind.Stages.CALAMITY.Threshold | 85 |
| Hive-Mind.Stages.CALAMITY.Global-Mob-Mutation-Chance | 0.28 |
| Hive-Mind.Stages.CALAMITY.Global-Mob-Health-Multiplier | 1.38 |
| Hive-Mind.Stages.CALAMITY.Global-Mob-Damage-Multiplier | 1.24 |
| Hive-Mind.Stages.CALAMITY.Global-Mob-Level-Boost | 18 |
| Hive-Mind.Stages.CALAMITY.Outbreak-Chance-Multiplier | 1.55 |
| Hive-Mind.Stages.CALAMITY.Storm-Chance-Per-Check | 0.06 |
| Hive-Mind.Stages.CALAMITY.Storm-Radius | 96 |
| Hive-Mind.Stages.CALAMITY.Storm-Duration-Seconds | 110 |
| Hive-Mind.Stages.CALAMITY.Storm-Max-Active | 1 |
| Hive-Mind.Stages.CALAMITY.Storm-Min-Gap-Seconds | 600 |
| Hive-Mind.Stages.CALAMITY.Storm-Mob-Pulse-Seconds | 25 |
| Hive-Mind.Stages.CALAMITY.Storm-Mobs-Per-Pulse | 2 |
| Hive-Mind.Stages.CALAMITY.Storm-Max-Mobs | 10 |
| Hive-Mind.Stages.CALAMITY.Storm-Mob-Extra-Level-Boost | 7 |
| Hive-Mind.Stages.CALAMITY.Storm-Mob-Health-Multiplier | 1.15 |
| Hive-Mind.Stages.CALAMITY.Storm-Mob-Damage-Multiplier | 1.05 |
| Hive-Mind.Stages.WORLDFALL.Threshold | 130 |
| Hive-Mind.Stages.WORLDFALL.Global-Mob-Mutation-Chance | 0.4 |
| Hive-Mind.Stages.WORLDFALL.Global-Mob-Health-Multiplier | 1.55 |
| Hive-Mind.Stages.WORLDFALL.Global-Mob-Damage-Multiplier | 1.35 |
| Hive-Mind.Stages.WORLDFALL.Global-Mob-Level-Boost | 25 |
| Hive-Mind.Stages.WORLDFALL.Outbreak-Chance-Multiplier | 1.8 |
| Hive-Mind.Stages.WORLDFALL.Storm-Chance-Per-Check | 0.1 |
| Hive-Mind.Stages.WORLDFALL.Storm-Radius | 120 |
| Hive-Mind.Stages.WORLDFALL.Storm-Duration-Seconds | 140 |
| Hive-Mind.Stages.WORLDFALL.Storm-Max-Active | 1 |
| Hive-Mind.Stages.WORLDFALL.Storm-Min-Gap-Seconds | 420 |
| Hive-Mind.Stages.WORLDFALL.Storm-Mob-Pulse-Seconds | 20 |
| Hive-Mind.Stages.WORLDFALL.Storm-Mobs-Per-Pulse | 2 |
| Hive-Mind.Stages.WORLDFALL.Storm-Max-Mobs | 14 |
| Hive-Mind.Stages.WORLDFALL.Storm-Mob-Extra-Level-Boost | 10 |
| Hive-Mind.Stages.WORLDFALL.Storm-Mob-Health-Multiplier | 1.25 |
| Hive-Mind.Stages.WORLDFALL.Storm-Mob-Damage-Multiplier | 1.1 |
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
| Natural-Outbreaks.Enabled | Yes |
| Natural-Outbreaks.Interval-Minutes | 30 |
| Natural-Outbreaks.Chance | 0.35 |
| Natural-Outbreaks.Max-Active-Corruptions | 10 |
| Natural-Outbreaks.Min-Distance-From-Spawn | 2000 |
| Natural-Outbreaks.Max-Distance-From-Spawn | 30000 |
| Natural-Outbreaks.World | world |
| Cleansing.Blocks-Per-Tick | 1000 |
| Cleansing.Tick-Delay | 2 |
| Cleansing.Particles | Yes |
| Cleansing.Sounds | Yes |
| Guardian-Rewards.Enabled | Yes |
| Guardian-Rewards.Rolls | 1 |
| Guardian-Rewards.Max-Drops | 1 |
| Guardian-Rewards.Bonus-Roll-Chance-Per-Level | 0.1 |
| Guardian-Rewards.Clear-Vanilla-Drops | Yes |
| Guardian-Rewards.Effects | Yes |
| Guardian-Rewards.Announce-Drops | No |
| Core-Rewards.Enabled | Yes |
| Core-Rewards.Rolls | 1 |
| Core-Rewards.Max-Drops | 1 |
| Core-Rewards.Bonus-Roll-Chance-Per-Level | 0.08 |
| Core-Rewards.Effects | Yes |
| Core-Rewards.Announce-Drops | Yes |
| Core-Rewards.Weapon-Weights.Voidrend-Blade | 22 |
| Core-Rewards.Weapon-Weights.Blightreaper-Axe | 20 |
| Core-Rewards.Weapon-Weights.Soulpiercer-Bow | 16 |
| Core-Rewards.Weapon-Weights.Voidscatter-Crossbow | 10 |
| Core-Rewards.Weapon-Weights.Riftbreaker-Mace | 17 |
| Core-Rewards.Weapon-Weights.Abyssal-Trident | 15 |
| Core-Rewards.Armor-Weights.Voidtouched-Helmet | 8 |
| Core-Rewards.Armor-Weights.Voidtouched-Chestplate | 8 |
| Core-Rewards.Armor-Weights.Voidtouched-Leggings | 8 |
| Core-Rewards.Armor-Weights.Voidtouched-Boots | 8 |
| Core-Weapons.Enabled | Yes |
| Core-Weapons.Hit-Effects | Yes |
| Core-Weapons.Bonus-Damage-Multiplier | 1.25 |
| Core-Weapons.Bonus-Damage-Per-Core-Level | 0.03 |
| Core-Weapons.Passives.Voidrend-Wither-Chance | 0.18 |
| Core-Weapons.Passives.Blightreaper-Poison-Chance | 0.16 |
| Core-Weapons.Passives.Blightreaper-Radius | 4 |
| Core-Weapons.Passives.Soulpiercer-Mark-Chance | 0.22 |
| Core-Weapons.Passives.Voidscatter-Burst-Chance | 0.14 |
| Core-Weapons.Passives.Voidscatter-Burst-Damage | 3.0 |
| Core-Weapons.Passives.Voidscatter-Radius | 3 |
| Core-Weapons.Passives.Riftbreaker-Shockwave-Chance | 0.18 |
| Core-Weapons.Passives.Riftbreaker-Shockwave-Damage | 4.0 |
| Core-Weapons.Passives.Riftbreaker-Radius | 5 |
| Core-Weapons.Passives.Abyssal-Pierce-Chance | 0.2 |
| Core-Weapons.Passives.Abyssal-Pierce-Damage | 3.0 |
| Spread.Enabled | Yes |
| Spread.Interval-Seconds | 600 |
| Spread.Chance | 0.12 |
| Spread.Max-Chunks-Per-Corruption | 300 |
| Mobs.Health-Multiplier | 3.5 |
| Mobs.Damage-Multiplier | 1.85 |
| Mobs.Rename-Mobs | Yes |
| Mobs.Name-Format | ☣ %prefix% %mob% ☣ [Lv %level%] %health_color%[%health%/%max_health%❤] |
| Mobs.Prevent-Sunlight-Burn | Yes |
| Mobs.Base-Level | 35 |
| Mobs.Level-Per-Core-Level | 10 |
| Mobs.Random-Level-Bonus | 5 |
| Mobs.Max-Health-Cap | 2048.0 |
| Mobs.Remove-When-Far-Away | Yes |
| Mobs.Prefixes | List of 8 items: Corrupted, Mutated, Voidtouched, Blighted, Twisted, Hollow, Decayed, Cursed |
| Mobs.Hostile-Spawning.Enabled | Yes |
| Mobs.Hostile-Spawning.Interval-Seconds | 20 |
| Mobs.Hostile-Spawning.Spawn-Amount-Per-Run | 4 |
| Mobs.Hostile-Spawning.Max-Mobs-Per-Corruption | 35 |
| Mobs.Hostile-Spawning.Spawn-Radius-From-Player | 30 |
| Mobs.Hostile-Spawning.Min-Distance-From-Player | 8 |
| Mobs.Hostile-Spawning.Spawn-Attempts | 20 |
| Mobs.Hostile-Spawning.Spawn-Particles | Yes |
| Mobs.Hostile-Spawning.Types | List of 6 items: ZOMBIE, SPIDER, HUSK, STRAY, DROWNED, CAVE_SPIDER |
| Mobs.Corrupted-Animals.Enabled | Yes |
| Mobs.Corrupted-Animals.Damage | 4.0 |
| Mobs.Corrupted-Animals.Chase-Speed | 0.28 |
| Mobs.Corrupted-Animals.Attack-Cooldown-Ms | 1000 |
| Visuals.Enabled | Yes |
| Visuals.Particle-Interval-Ticks | 40 |
| Visuals.Core-Particles | Yes |
| Visuals.Player-Ambience | Yes |
| Visuals.Ambient-Sounds | Yes |
| Dynmap.Enabled | Yes |
| Dynmap.Fill-Opacity | 0.25 |
| Dynmap.Line-Opacity | 0.9 |
| Player-Debuffs.Enabled | Yes |
| Player-Debuffs.Outer.Darkness.Amplifier | 0 |
| Player-Debuffs.Outer.Darkness.Duration-Ticks | 80 |
| Player-Debuffs.Outer.Slowness.Amplifier | 0 |
| Player-Debuffs.Outer.Slowness.Duration-Ticks | 100 |
| Player-Debuffs.Core.Radius | 24 |
| Player-Debuffs.Core.Mining-Fatigue.Amplifier | 1 |
| Player-Debuffs.Core.Mining-Fatigue.Duration-Ticks | 100 |
| Player-Debuffs.Core.Darkness.Amplifier | 1 |
| Player-Debuffs.Core.Darkness.Duration-Ticks | 100 |
| Guardian.Enabled | Yes |
| Guardian.Spawn-Radius | 2 |
| Guardian.Scan-Radius | 96 |
| Guardian.Spawn-Once | Yes |
| Guardian.Name | ☠ Core Guardian ☠ |

## Core and guardian

The core block material is configurable (default specified in config, fallback `RESPAWN_ANCHOR`). `CorruptionGuardianTask` and `CorruptionGuardianListener` can enforce a guardian battle before successful cleansing. Separate rewards, weapons and item drops are configured. The guardian and LevelCraft boss systems do **not** use ordinary mob multipliers.

## Spread, terrain and restoration

`CorruptionSpreadTask` applies periodic spread rolls and a max-chunk limit. `CorruptionManager` records the changed chunks and can restore or cleanse affected blocks; visual repairs handle unloaded chunks and restart scenarios. Corrupted terrain may use mycelium, soul sand, soul soil, netherrack, blackstone, sculk, soul fire and other effects depending on stage.

## Hive and storms

`CorruptionHiveManager` tracks the global impact of active cores; `CorruptionStormManager` can trigger special storm events. `CorruptionHiveMobListener` handles modified encounter mobs. Discord hooks can announce outbreaks, guardian appearances, cleansing and stage transitions.

## Map/sign integration

The plugin exposes dynamic polygons/POI markers on Dynmap/BlueMap when available. `CorruptionSignBoard` can display top corruption areas.

[Corruption levels](Corruption-Levels) · [Bosses](Bosses-Overview) · [Map integrations](Maps-and-Discord)

---

[← Wiki home](Home) · [All pages](All-Pages)
