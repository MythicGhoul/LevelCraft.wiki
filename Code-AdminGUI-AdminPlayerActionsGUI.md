# AdminPlayerActionsGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminPlayerActionsGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminPlayerActionsGUI.java` · **Package:** `AdminGUI` · **Lines:** 412.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Player"` |
| `SIZE` | `int` | `54` |
| `MAX_LEVEL` | `int` | `50` |
| `ICONS` | `Map<String, Material>` | `new LinkedHashMap<>()` |

## Persistent data keys

| PDC key |
| --- |
| `admin_target` |
| `admin_skill` |
| `admin_action` |

## Configuration paths read directly

| Path |
| --- |
| `Souls.Starting` |
| `Player-Stats.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setPlayersGUI(AdminPlayersGUI playersGUI)` | `void` | public |
| `open(Player admin, Player target, int ignoredPage)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `returnOffline(Player admin)` | `void` | private |
| `cyclePath(Player target, int direction)` | `void` | private |
| `cycleRace(Player target, int direction)` | `void` | private |
| `indexOfIgnoreCase(List<String> values, String needle)` | `int` | private |
| `adjustSouls(Player target, int amount)` | `void` | private |
| `resetPrestige(Player target)` | `void` | private |
| `setAllSkills(Player target, int level)` | `void` | private |
| `adjustSkillLevel(Player target, String skill, int amount)` | `void` | private |
| `setSkillLevel(Player target, String skill, int level)` | `void` | private |
| `setSkillLevel(Player target, SkillType type, int level)` | `void` | private |
| `clearLockedMilestones(Player target, SkillType type, int currentLevel)` | `void` | private |
| `header(Player admin, Player target)` | `ItemStack` | private |
| `skillButton(Player admin, Player target, String skill)` | `ItemStack` | private |
| `pathButton(Player target)` | `ItemStack` | private |
| `raceButton(Player target)` | `ItemStack` | private |
| `soulsButton(Player target)` | `ItemStack` | private |
| `characterCardItem(Player target)` | `ItemStack` | private |
| `getSkillType(String skill)` | `SkillType` | private |
| `actionButton(Player target, String action, Material material, String name, String... lore)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `PrestigeSystem.PrestigeManager` |
| `PlayerSkills.Combat` |
| `PlayerSkills.Exploration` |
| `RaceSystems.RaceManager` |
| `RaceSystems.RaceType` |
| `RankManagement.RankConfig` |
| `RankManagement.RankManager` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
