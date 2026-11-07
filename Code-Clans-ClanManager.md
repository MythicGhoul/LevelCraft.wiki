# ClanManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanManager.java` · **Package:** `Clans` · **Lines:** 725.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Clans` |
| `Clan-System.Claims.Mode` |
| `Clan-System.Claims.Flags.Defaults.` |
| `Clan-System.Claims.Starting-Claims` |
| `Clan-System.Claims.Levels-Per-Claim` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | private |
| `save()` | `void` | public |
| `load()` | `void` | public |
| `getClanIdFromName(String name)` | `String` | public |
| `isClanNameTaken(String name, String exceptClanId)` | `boolean` | private |
| `getClaimMode()` | `String` | public |
| `isEconomyClaimMode()` | `boolean` | public |
| `isClaimLimitEnabled()` | `boolean` | public |
| `getClaimDisplay(ClanData clan)` | `String` | public |
| `loadFlags(ClanData clan, String path)` | `void` | private |
| `getDefaultFlagValue(ClanFlag flag)` | `boolean` | public |
| `isFlagEnabled(ClanData clan, ClanFlag flag)` | `boolean` | public |
| `isFlagEnabled(Chunk chunk, ClanFlag flag)` | `boolean` | public |
| `setFlag(UUID actor, ClanFlag flag, boolean enabled)` | `boolean` | public |
| `toggleFlag(UUID actor, ClanFlag flag)` | `boolean` | public |
| `getCreateFailReason(UUID owner, String name)` | `String` | public |
| `getRenameFailReason(UUID actor, String newName)` | `String` | public |
| `renameClan(UUID actor, String newName)` | `boolean` | public |
| `getClaimFailReason(UUID uuid, Chunk chunk)` | `String` | public |
| `getUnclaimFailReason(UUID uuid, Chunk chunk)` | `String` | public |
| `clanExists(String id)` | `boolean` | public |
| `getClan(String id)` | `ClanData` | public |
| `getPlayerClan(UUID uuid)` | `ClanData` | public |
| `hasClan(UUID uuid)` | `boolean` | public |
| `createClan(UUID owner, String name)` | `boolean` | public |
| `generateClanColor()` | `int` | private |
| `getPlayerName(UUID uuid)` | `String` | private |
| `invite(UUID inviter, UUID target)` | `void` | public |
| `hasInvite(UUID target, String clanId)` | `boolean` | public |
| `promote(UUID actor, UUID target)` | `boolean` | public |
| `demote(UUID actor, UUID target)` | `boolean` | public |
| `isClanMember(UUID a, UUID b)` | `boolean` | public |
| `isAdjacentToOwnClaim(ClanData clan, Chunk chunk)` | `boolean` | public |
| `acceptInvite(UUID target, String clanId)` | `boolean` | public |
| `kick(UUID actor, UUID target)` | `boolean` | public |
| `leave(UUID uuid)` | `boolean` | public |
| `disband(UUID uuid)` | `boolean` | public |
| `getClaimKey(Chunk chunk)` | `String` | public |
| `getClaimOwner(Chunk chunk)` | `ClanData` | public |
| `isClaimed(Chunk chunk)` | `boolean` | public |
| `claim(UUID uuid, Chunk chunk)` | `boolean` | public |
| `unclaim(UUID uuid, Chunk chunk)` | `boolean` | public |
| `getClanTotalLevels(ClanData clan)` | `int` | public |
| `getMaxClaims(ClanData clan)` | `int` | public |
| `getClans()` | `Collection<ClanData>` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
