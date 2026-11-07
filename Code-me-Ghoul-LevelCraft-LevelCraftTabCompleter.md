# LevelCraftTabCompleter — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/me/Ghoul/LevelCraft/LevelCraftTabCompleter.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/me/Ghoul/LevelCraft/LevelCraftTabCompleter.java` · **Package:** `me/Ghoul/LevelCraft` · **Lines:** 1054.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onTabComplete(CommandSender sender, Command cmd, String label, String[] args)` | `List<String>` | public |
| `getSocketSlotOptions()` | `List<String>` | private |
| `getBossSpawnerIds()` | `List<String>` | private |
| `filter(List<String> options, String current)` | `List<String>` | private |
| `getTieredFurnaceIds()` | `List<String>` | private |
| `getMiscItemIds()` | `List<String>` | private |
| `getSpellIds()` | `List<String>` | private |
| `getOnlinePlayers()` | `List<String>` | private |
| `getSkills()` | `List<String>` | private |
| `getLevels()` | `List<String>` | private |
| `getGearMaterials()` | `List<String>` | private |
| `getGemIds()` | `List<String>` | private |
| `getSpawnerMobTabs()` | `List<String>` | private |
| `getRarityIds()` | `List<String>` | private |
| `getBombIds()` | `List<String>` | private |
| `getForgeCoreIds()` | `List<String>` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `MagicItems.SpellData` |
| `MagicItems.SpellRegistry` |
| `Quests.QuestData` |
| `RankManagement.RankPathSignListener` |
| `RaceSystems.RaceSignListener` |
| `SocketSystem.GemType` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
