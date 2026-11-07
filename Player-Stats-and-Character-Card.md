# Character Card and Player Statistics

*[Players](Home) · [All articles](All-Pages)*

> **Source of truth:** `PlayerStats.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Players can inspect their LevelCraft progression through `/stats`, `/profile` and `/lc stats`. The Character Card GUI exposes a combination of active progression data and optional integrations.

## Data families

- Player identity, race, selected path and active guild rank.
- Individual skill levels, XP, Total Level and prestige.
- Player HP, maximum HP, mana pool, regen and combat statistics.
- Currency, souls, achievements/discoveries and configured progression data.
- Quest completion/activity and individual unlocks.
- Party/clan data, claimed territory, kills/deaths and other counters where stored.
- Known spells, active loadout slots, equipment Power Level and sockets.

The exact displayed items depend on loaded managers and whether optional systems are enabled. See the exhaustive [PlaceholderAPI reference](PlaceholderAPI-Reference) for machine-readable properties.

**Source:** `Utils/PlayerStats.java`, `Utils/StatsConfig.java`, `Utils/PlayerStatsConfiguration.java`, `Utils/SqlStatsConfiguration.java`, `Utils/StatsDatabase.java`, `Utils/Placeholders.java`.

[Skills](Skills-Overview) · [Races](Races-Overview) · [Paths](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
