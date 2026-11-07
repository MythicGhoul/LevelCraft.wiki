# RankConfig — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankConfig.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RankManagement/RankConfig.java` · **Package:** `RankManagement` · **Lines:** 453.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Settings.Enabled` |
| `Settings.Allow-Change` |
| `Settings.Change-Cost` |
| `Settings.Use-Total-Level` |
| `Settings.Shrines.Enabled` |
| `Settings.Shrines.Require-Confirmation` |
| `Settings.Shrines.Confirmation-Seconds` |
| `Settings.Shrines.Protect-Signs` |
| `Settings.Shrines.Lightning-On-Selection` |
| `Settings.Shrines.Deity-Name` |
| `Settings.Shrines.Sign-Lines` |
| `Ranks.` |
| `Ranks` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup(JavaPlugin plugin)` | `void` | public |
| `setup()` | `void` | public |
| `getConfig()` | `FileConfiguration` | public |
| `save()` | `void` | public |
| `reload()` | `void` | public |
| `createDefaults()` | `void` | private |
| `createRankDefaults(String id, String displayName, String icon, int slot, String primarySkill, String secondarySkill, String passiveSet, List<String> lore, String[][] titles)` | `void` | private |
| `setIfMissing(String path, Object value)` | `void` | private |
| `migratePlayerFacingNames()` | `void` | private |
| `migratePathText(String rankId, String oldPlural, String newName, String newPlural, String displayName)` | `void` | private |
| `migrateThiefTitles()` | `void` | private |
| `migrateDefaultTitle(String path, String oldDefault, String newDefault)` | `void` | private |
| `migrateString(String path, String oldName, String oldPlural, String newName, String newPlural)` | `void` | private |
| `replaceTerms(String value, String oldName, String oldPlural, String newName, String newPlural)` | `String` | private |
| `isEnabled()` | `boolean` | public |
| `canChangePath()` | `boolean` | public |
| `getChangeCost()` | `int` | public |
| `useTotalLevel()` | `boolean` | public |
| `isShrineSelectionEnabled()` | `boolean` | public |
| `requireShrineConfirmation()` | `boolean` | public |
| `getShrineConfirmationSeconds()` | `int` | public |
| `protectShrineSigns()` | `boolean` | public |
| `shrineLightningEnabled()` | `boolean` | public |
| `getShrineDeityName()` | `String` | public |
| `getShrineSignLines(String rank)` | `List<String>` | public |
| `getShrineDialogue(String rank)` | `String` | public |
| `getShrineBlessing(String rank)` | `String` | public |
| `isValidRank(String rank)` | `boolean` | public |
| `isRankEnabled(String rank)` | `boolean` | public |
| `getRanksSection()` | `ConfigurationSection` | public |
| `getDisplayName(String rank)` | `String` | public |
| `getPlainDisplayName(String rank)` | `String` | public |
| `getIcon(String rank)` | `Material` | public |
| `getSlot(String rank)` | `int` | public |
| `getPrimarySkill(String rank)` | `String` | public |
| `getSecondarySkill(String rank)` | `String` | public |
| `getPassiveSet(String rank)` | `String` | public |
| `getLore(String rank)` | `List<String>` | public |
| `resolveRankId(String input)` | `String` | public |
| `getPublicPathNames()` | `List<String>` | public |
| `colour(String text)` | `String` | public |
| `colourList(List<String> list)` | `List<String>` | public |
| `stripColour(String text)` | `String` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
