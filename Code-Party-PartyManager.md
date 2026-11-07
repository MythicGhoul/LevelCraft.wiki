# PartyManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Party/PartyManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Party/PartyManager.java` · **Package:** `Party` · **Lines:** 660.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Party-System.Enabled` |
| `Party-System.Auto-Create-On-Invite` |
| `Party-System.EXP-Sharing.Enabled` |
| `Party-System.EXP-Sharing.Share-Percent` |
| `Party-System.EXP-Sharing.Minimum-Shared-EXP` |
| `Party-System.EXP-Sharing.Require-Same-World` |
| `Party-System.EXP-Sharing.Require-Nearby` |
| `Party-System.Share-Radius` |
| `Party-System.EXP-Sharing.Message-Cooldown-Seconds` |
| `Party-System.EXP-Sharing.Action-Bar.Enabled` |
| `Party-System.EXP-Sharing.Chat-Message.Enabled` |
| `Party-System.Max-Size` |
| `Party-System.Invite-Timeout-Seconds` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `shutdown()` | `void` | public |
| `isEnabled()` | `boolean` | public |
| `isPartyXpGranting()` | `boolean` | public |
| `getParty(UUID playerId)` | `Party` | public |
| `getParty(Player player)` | `Party` | public |
| `isInParty(UUID playerId)` | `boolean` | public |
| `createParty(Player leader)` | `boolean` | public |
| `invite(Player inviter, Player target)` | `boolean` | public |
| `acceptInvite(Player player)` | `boolean` | public |
| `denyInvite(Player player)` | `boolean` | public |
| `leaveParty(Player player, boolean announce)` | `boolean` | public |
| `leaveParty(UUID playerId, String playerName, boolean announce)` | `boolean` | public |
| `leaveByCommand(Player player)` | `boolean` | public |
| `kick(Player leader, Player target)` | `boolean` | public |
| `disbandByCommand(Player player)` | `boolean` | public |
| `disbandParty(Party party, boolean notify)` | `void` | public |
| `sendPartyInfo(Player player)` | `void` | public |
| `sendHelp(Player player)` | `void` | public |
| `sendPartyChat(Player player, String message)` | `boolean` | public |
| `shareSkillXP(Player earner, Object skill, double originalAmount)` | `void` | public |
| `shareSkillXP(Player earner, Object skill, int originalAmount)` | `void` | public |
| `canReceiveSharedXP(Player earner, Player member)` | `boolean` | private |
| `grantSharedSkillXP(Player player, Object skill, String skillName, int amount)` | `boolean` | private |
| `resolveSkillType(Object skill, String skillName)` | `SkillType` | private |
| `isSkillSharingEnabled(String skillName)` | `boolean` | private |
| `normaliseSkillName(Object skill)` | `String` | private |
| `toConfigSkillName(String skillName)` | `String` | private |
| `sendSharedXPMessage(Player receiver, Player earner, String skillName, int amount)` | `void` | private |
| `getMaxSize()` | `int` | private |
| `getInviteTimeoutSeconds()` | `int` | private |
| `incrementStat(UUID uuid, String stat, int amount)` | `void` | private |
| `send(Player player, String path)` | `void` | private |
| `send(Player player, String path, Map<String, String> placeholders)` | `void` | private |
| `message(String path, Map<String, String> placeholders)` | `String` | private |
| `placeholders(String... values)` | `Map<String, String>` | private |
| `safeName(UUID uuid, String fallback)` | `String` | private |
| `warnOnce(String key, String message)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
