# Public LevelCraft API and Events

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/api/*` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft includes an `api` package intended for other plugins to query live progression and subscribe to skill events.

## Interfaces and entry points

| API type | Source lines |
| --- | --- |
| [BossInfo](Code-api-BossInfo) | 32 |
| [BossSpawnerInfo](Code-api-BossSpawnerInfo) | 67 |
| [ClanFlag](Code-api-ClanFlag) | 14 |
| [ClanInfo](Code-api-ClanInfo) | 71 |
| [ClanRole](Code-api-ClanRole) | 8 |
| [CorruptionInfo](Code-api-CorruptionInfo) | 54 |
| [GemType](Code-api-GemType) | 46 |
| [LevelCraftAPI](Code-api-LevelCraftAPI) | 483 |
| [LevelCraftAPIImpl](Code-api-LevelCraftAPIImpl) | 1591 |
| [LevelCraftLevelUpEvent](Code-api-LevelCraftLevelUpEvent) | 76 |
| [LevelCraftPrestigeEvent](Code-api-LevelCraftPrestigeEvent) | 57 |
| [LevelCraftProvider](Code-api-LevelCraftProvider) | 32 |
| [LevelCraftXPEvent](Code-api-LevelCraftXPEvent) | 93 |
| [QuestInfo](Code-api-QuestInfo) | 98 |
| [QuestLineInfo](Code-api-QuestLineInfo) | 47 |
| [QuestTier](Code-api-QuestTier) | 11 |
| [QuestType](Code-api-QuestType) | 17 |
| [RarityType](Code-api-RarityType) | 11 |
| [SkillType](Code-api-SkillType) | 15 |
| [SoulType](Code-api-SoulType) | 6 |

## Available event classes

- `LevelCraftLevelUpEvent`: emitted on a player skill level-up.
- `LevelCraftPrestigeEvent`: emitted on prestige actions.
- `LevelCraftXPEvent`: emitted on XP gains where the manager calls the API.

Use `LevelCraftProvider`/`LevelCraftAPI` to access a loaded running plugin instance. Treat event handler mutation/cancellation behavior according to each class's declared methods.

[Source API classes](Code-Package-api)

---

[← Wiki home](Home) · [All pages](All-Pages)
