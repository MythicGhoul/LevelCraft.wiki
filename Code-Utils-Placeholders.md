# Placeholders — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/Placeholders.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/Placeholders.java` · **Package:** `Utils` · **Lines:** 1321.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onChat` | `AsyncPlayerChatEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Bosses.` |
| `Bosses` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getIdentifier()` | `@NonNull String` | public |
| `getAuthor()` | `@NonNull String` | public |
| `getVersion()` | `@NonNull String` | public |
| `persist()` | `boolean` | public |
| `onChat(AsyncPlayerChatEvent event)` | `void` | public |
| `onPlaceholderRequest(Player player, @NonNull String identifier)` | `String` | public |
| `getBossSpawnerPlaceholder(String identifier)` | `String` | private |
| `getBossPlaceholder(String identifier)` | `String` | private |
| `getSpawnerIgnoreCase(BossSpawnerManager manager, String id)` | `BossSpawner` | private |
| `findBossIdIgnoreCase(String input)` | `String` | private |
| `getBossDisplayName(String bossId)` | `String` | private |
| `hasActiveBoss(BossSpawner spawner)` | `boolean` | private |
| `formatDuration(long millis)` | `String` | private |
| `cleanNumber(double value)` | `String` | private |
| `parseTrailingField(String raw, List<String> fields)` | `ParsedPlaceholder` | private |
| `ParsedPlaceholder(String id, String field)` | `record` | private |
| `getTopClanPlaceholder(String identifier)` | `String` | private |
| `getTopClansByMembers()` | `List<TopClan>` | private |
| `TopClan(String id, String name, String leader, int members, int claims)` | `record` | private |
| `getTopPlaceholder(String identifier)` | `String` | private |
| `getMaxSouls(Player player)` | `int` | private |
| `cleanStatNumber(double value)` | `String` | private |
| `getTopPlayers()` | `List<TopPlayer>` | private |
| `TopPlayer(String name, int totalLevel)` | `record` | private |
| `getPrestige(Player player)` | `int` | private |
| `getSouls(Player player)` | `int` | private |
| `getTotalLevel(Player player)` | `int` | private |
| `getSkillLevel(Player player, SkillType skill)` | `int` | private |
| `getMaxHealth(Player player)` | `double` | private |
| `getGuildRank(Player player, boolean display)` | `String` | private |
| `getParty(Player player)` | `Party.Party` | private |
| `getPlayerName(UUID uuid)` | `String` | private |
| `getQuestCount(Player player, String what)` | `int` | private |
| `getQuestPlaceholder(Player player, String raw)` | `String` | private |
| `getSkillPlaceholder(Player player, String raw)` | `String` | private |
| `spellKnowledge()` | `MagicItems.SpellDiscoveryManager` | private |
| `getKnownSpellCount(Player player)` | `int` | private |
| `getUsableSpellCount(Player player)` | `int` | private |
| `getSpellPlaceholder(Player player, String raw)` | `String` | private |
| `getSelectedWandSpell(Player player)` | `String` | private |
| `getTotalDiscoveries(Player player)` | `int` | private |
| `getDiscoveriesPlaceholder(Player player, String raw)` | `String` | private |
| `getFishingEventCatches(Player player)` | `int` | private |
| `getNearbyWolfCount(Player player)` | `int` | private |
| `getShrinesCount(boolean onlyActive)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `BossData.BossData` |
| `BossSpawnerHandlers.BossSpawner` |
| `BossSpawnerHandlers.BossSpawnerManager` |
| `Clans.ClanData` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ManaSystem.ManaManager` |
| `RaceSystems.RaceManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
