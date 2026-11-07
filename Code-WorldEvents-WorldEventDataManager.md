# WorldEventDataManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/WorldEvents/WorldEventDataManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/WorldEvents/WorldEventDataManager.java` · **Package:** `WorldEvents` · **Lines:** 275.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Blood-Moon` |
| `Blood-Moon.Import-Into-WorldEvents` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | private |
| `setupFishingEventFile()` | `void` | private |
| `setupBloodMoonEventFile()` | `void` | private |
| `isMostlyEmpty(FileConfiguration config)` | `boolean` | private |
| `addFishingDefaults()` | `void` | private |
| `addBloodMoonDefaults()` | `void` | private |
| `importLegacyBloodMoonConfig(boolean onlyIfNewFile)` | `void` | private |
| `copySection(ConfigurationSection source, String targetPath, boolean overwrite)` | `void` | private |
| `getFishingEventConfig()` | `FileConfiguration` | public |
| `getBloodMoonEventConfig()` | `FileConfiguration` | public |
| `reloadFishingEventConfig()` | `void` | public |
| `reloadBloodMoonEventConfig()` | `void` | public |
| `reloadAllWorldEventConfigs()` | `void` | public |
| `saveFishingEventConfig()` | `void` | public |
| `saveBloodMoonEventConfig()` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
