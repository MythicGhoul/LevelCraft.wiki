# ClanDynmapHook — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanDynmapHook.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanDynmapHook.java` · **Package:** `Clans` · **Lines:** 304.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | private |
| `refreshAll()` | `void` | public |
| `createClaimMarker(ClanData clan, String claimKey)` | `void` | public |
| `deleteClaimMarker(ClanData clan, Chunk chunk)` | `void` | public |
| `buildClanDescription(ClanData clan)` | `String` | private |
| `appendRow(StringBuilder sb, String label, String value)` | `void` | private |
| `getLeaderName(ClanData clan)` | `String` | private |
| `resolvePlayerName(Object value)` | `String` | private |
| `resolveUuid(UUID uuid)` | `String` | private |
| `getMemberCount(ClanData clan)` | `int` | private |
| `getClanLevel(ClanData clan, int memberCount)` | `int` | private |
| `callMethod(ClanData clan, String methodName)` | `Object` | private |
| `callManagerMethod(String methodName, Object argument)` | `Object` | private |
| `safe(String value)` | `String` | private |
| `escape(String input)` | `String` | private |
| `isEnabled()` | `boolean` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
