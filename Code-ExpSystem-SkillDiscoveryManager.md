# SkillDiscoveryManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/SkillDiscoveryManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/SkillDiscoveryManager.java` · **Package:** `ExpSystem` · **Lines:** 252.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup(Main instance)` | `void` | public |
| `discover(Player player, SkillType skill, String id, String title, int xp)` | `boolean` | public |
| `markDiscovery(Player player, SkillType skill, String id)` | `boolean` | public |
| `hasDiscovery(Player player, SkillType skill, String id)` | `boolean` | public |
| `touchPlayer(Player player)` | `void` | public |
| `resetDiscovery(Player player, SkillType skill, String id)` | `boolean` | public |
| `resetSkillDiscoveries(Player player, SkillType skill)` | `boolean` | public |
| `resetAllDiscoveries(Player player)` | `boolean` | public |
| `getCompletedCount(Player player, SkillType skill)` | `int` | public |
| `reload()` | `void` | public |
| `save()` | `void` | public |
| `updateStoredName(Player player, boolean saveIfChanged)` | `void` | private |
| `getPlayerBase(Player player)` | `String` | private |
| `normalizeId(String id)` | `String` | private |
| `prettySkillName(SkillType skill)` | `String` | private |
| `isReady()` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
