# RaceManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RaceSystems/RaceManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RaceSystems/RaceManager.java` · **Package:** `RaceSystems` · **Lines:** 257.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `race_elf_health` |
| `race_dwarf_speed` |
| `race_dwarf_knockback` |
| `race_beastkin_speed` |
| `race_elf_forest_speed` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `init(Main main)` | `void` | public |
| `ensurePlayerData(Player player)` | `void` | public |
| `getRace(Player player)` | `RaceType` | public |
| `getRaceId(Player player)` | `String` | public |
| `getRaceDisplayName(Player player)` | `String` | public |
| `getRacePlainName(Player player)` | `String` | public |
| `getRaceTitle(Player player)` | `String` | public |
| `getRaceDrawback(Player player)` | `String` | public |
| `getRaceDrawbackDescription(Player player)` | `String` | public |
| `hasChosenRace(Player player)` | `boolean` | public |
| `chooseRace(Player player, RaceType race)` | `boolean` | public |
| `setRace(Player player, RaceType race)` | `void` | public |
| `resetRace(Player player)` | `void` | public |
| `getXpMultiplier(Player player, SkillType skillType)` | `double` | public |
| `applyXpBonus(Player player, SkillType skillType, int amount)` | `int` | public |
| `applyAttributePassives(Player player)` | `void` | public |
| `setElfForestSpeed(Player player, boolean enabled)` | `void` | public |
| `removeAttributePassives(Player player)` | `void` | public |
| `addModifier(Player player, Attribute attribute, NamespacedKey key, double amount, AttributeModifier.Operation operation)` | `void` | private |
| `removeModifier(Player player, Attribute attribute, NamespacedKey key)` | `void` | private |
| `clampHealthToMaximum(Player player)` | `void` | private |
| `ensureKeys()` | `void` | private |
| `getRacePath(Player player)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
