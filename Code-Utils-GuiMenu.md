# GuiMenu — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/GuiMenu.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/GuiMenu.java` · **Package:** `Utils` · **Lines:** 1532.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `SIZE` | `int` | `36` |
| `CHARACTER_TITLE` | `String` | `ChatColor.DARK_PURPLE + "Character Profile"` |
| `MAX_LEVEL` | `int` | `50` |
| `BAR_LENGTH` | `int` | `30` |
| `SKILL_ICONS` | `Map<String, Material>` | `new HashMap<>()` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `openGUI(Player player)` | `void` | public |
| `openMilestonesGUI(Player player)` | `void` | public |
| `openSkillUnlocksGUI(Player player, String skill)` | `void` | public |
| `getSkillUnlockTitle(String skill)` | `String` | private |
| `createSkillUnlockHeader(Player player, String skill)` | `ItemStack` | private |
| `createSkillUnlockItem(Player player, String skill, int level)` | `ItemStack` | private |
| `createMilestoneItem(Player player, String skill)` | `ItemStack` | private |
| `openCharacterProfile(Player player)` | `void` | public |
| `ascensionSummary(Player player)` | `ItemStack` | private |
| `raceItem(Player player, RaceType race)` | `ItemStack` | private |
| `pathItem(Player player, boolean chosen, String pathId)` | `ItemStack` | private |
| `fmt(double value)` | `String` | private |
| `attribute(Player player, org.bukkit.attribute.Attribute type)` | `String` | private |
| `stat(Player player, org.bukkit.Statistic statistic)` | `int` | private |
| `stat(Player player, org.bukkit.Statistic statistic, Material material)` | `int` | private |
| `playtime(Player player)` | `String` | private |
| `masteredSkills(Player player)` | `int` | private |
| `profileItem(Material material, String name, String... lore)` | `ItemStack` | private |
| `characterCard(Player player)` | `ItemStack` | private |
| `createSkillItem(String uuid, String skill)` | `ItemStack` | private |
| `getUnlockStatus(int currentLevel, int requiredLevel)` | `String` | private |
| `getUnlockLevels(String skill)` | `int[]` | private |
| `getNextMilestone(int level)` | `int` | private |
| `getNextMilestone(int level, String skill)` | `int` | private |
| `getPreviousMilestone(int level)` | `int` | private |
| `getPreviousMilestone(int level, String skill)` | `int` | private |
| `getMilestoneProgressPercent(int level, int previous, int next)` | `int` | private |
| `addMilestoneLine(List<String> lore, Player player, String skill, int level, String name)` | `void` | private |
| `getMilestoneDescription(String skill, int level)` | `List<String>` | private |
| `getMilestoneColor(int level)` | `String` | private |
| `hasMilestone(Player player, String skill, int level)` | `boolean` | private |
| `getLvl(String uuid, String skill)` | `int` | private |
| `getExp(String uuid, String skill)` | `int` | private |
| `getReq(String uuid, String skill)` | `int` | private |
| `getOnlinePlayer(String uuid)` | `Player` | private |
| `getSkillType(String skill)` | `SkillType` | private |
| `progressBar(int percent)` | `String` | private |
| `divider()` | `String` | private |
| `createCloseButton()` | `ItemStack` | private |
| `createMilestonesButton()` | `ItemStack` | private |
| `createBackButton()` | `ItemStack` | private |
| `createHeaderItem()` | `ItemStack` | private |
| `fillBackground(Inventory inv)` | `void` | private |
| `glass(Material material)` | `ItemStack` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `isMainStatsTitle(String title, Player player)` | `boolean` | private |
| `isOldMilestoneTitle(String title)` | `boolean` | private |
| `isSkillUnlockTitle(String title)` | `boolean` | private |
| `getSkillFromUnlockTitle(String strippedTitle)` | `String` | private |
| `getUnlockLevelFromSlot(int slot)` | `int` | private |
| `getCharacterSkillFromSlot(int slot)` | `String` | private |
| `getSkillFromMainSlot(int slot)` | `String` | private |
| `getTierName(int level)` | `String` | private |
| `getTierColor(int level)` | `ChatColor` | private |
| `getMilestoneName(String skill, int level)` | `String` | private |
| `getDefaultUnlockName(String skill, int level)` | `String` | private |
| `getDefaultUnlockDescription(String skill, int level)` | `List<String>` | private |
| `lines(String... lines)` | `List<String>` | private |
| `isMissingLangList(List<String> configured, String path)` | `boolean` | private |
| `normaliseSkill(String skill)` | `String` | private |
| `getClanDisplay(Player player)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Clans.ClanData` |
| `ExpSystem.MilestoneManager` |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ManaSystem.ManaManager` |
| `PrestigeSystem.PrestigeManager` |
| `PrestigeSystem.PrestigePerk` |
| `RaceSystems.RaceManager` |
| `RaceSystems.RaceType` |
| `RankManagement.RankConfig` |
| `RankManagement.RankManager` |
| `SoulSystem.SoulsManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
