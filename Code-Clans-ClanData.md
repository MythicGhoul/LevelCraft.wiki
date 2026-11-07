# ClanData — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanData.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanData.java` · **Package:** `Clans` · **Lines:** 138.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `getName()` | `String` | public |
| `setName(String name)` | `void` | public |
| `getColor()` | `int` | public |
| `setColor(int color)` | `void` | public |
| `getLeader()` | `UUID` | public |
| `getCommanders()` | `Set<UUID>` | public |
| `getMembers()` | `Set<UUID>` | public |
| `getClaims()` | `Set<String>` | public |
| `getFlags()` | `Map<ClanFlag, Boolean>` | public |
| `hasFlagOverride(ClanFlag flag)` | `boolean` | public |
| `isFlagEnabled(ClanFlag flag, boolean fallback)` | `boolean` | public |
| `setFlag(ClanFlag flag, boolean enabled)` | `void` | public |
| `isMember(UUID uuid)` | `boolean` | public |
| `getRole(UUID uuid)` | `ClanRole` | public |
| `canManage(UUID uuid)` | `boolean` | public |
| `hasHome()` | `boolean` | public |
| `setHome(org.bukkit.Location loc)` | `void` | public |
| `getHome()` | `org.bukkit.Location` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
