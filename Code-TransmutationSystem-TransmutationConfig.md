# TransmutationConfig — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationConfig.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationConfig.java` · **Package:** `TransmutationSystem` · **Lines:** 227.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Settings.Breakdown-Return-Multiplier` |
| `Creation-Multipliers.` |
| `Creation-Multipliers.PLAYER_SOUL` |
| `Settings.Maximum-Aether-Balance` |
| `Settings.Maximum-TV-Balance` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `reload()` | `void` | public |
| `writeDefaults()` | `void` | private |
| `vanilla(Material material, long value)` | `void` | private |
| `def(String path, Object value)` | `void` | private |
| `get()` | `YamlConfiguration` | public |
| `breakdownMultiplier()` | `double` | public |
| `creationMultiplier(TransmutationKind kind)` | `double` | public |
| `playerSoulCreationMultiplier()` | `double` | public |
| `maxBalance()` | `long` | public |
| `migrateLegacyKeys()` | `void` | private |
| `remove(String path)` | `boolean` | private |
| `move(String oldPath, String newPath)` | `boolean` | private |
| `save()` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
