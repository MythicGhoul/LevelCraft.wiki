# ClanGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanGUI.java` · **Package:** `Clans` · **Lines:** 1079.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAIN_TITLE` | `String` | `"Clan Management"` |
| `MEMBERS_TITLE` | `String` | `"Clan Members"` |
| `MEMBER_MANAGE_TITLE` | `String` | `"Manage Clan Member"` |
| `CLAIMS_TITLE` | `String` | `"Clan Claims"` |
| `HOME_TITLE` | `String` | `"Clan Home"` |
| `INVITES_TITLE` | `String` | `"Invite Player"` |
| `COLOR_TITLE` | `String` | `"Clan Color"` |
| `FLAGS_TITLE` | `String` | `"Clan Claim Flags"` |
| `DISBAND_TITLE` | `String` | `"Confirm Disband"` |

## Persistent data keys

| PDC key |
| --- |
| `clan_gui_member` |
| `clan_gui_flag` |

## Configuration paths read directly

| Path |
| --- |
| `Prefix` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `prefix()` | `String` | private |
| `colour(String text)` | `String` | private |
| `claimModeText()` | `String` | private |
| `hasClan(Player player)` | `boolean` | private |
| `canManage(Player player, ClanData clan)` | `boolean` | private |
| `isLeader(Player player, ClanData clan)` | `boolean` | private |
| `openMain(Player player)` | `void` | public |
| `openMembers(Player player)` | `void` | private |
| `openMemberManage(Player player, UUID targetUuid)` | `void` | private |
| `openClaims(Player player)` | `void` | private |
| `openHome(Player player)` | `void` | private |
| `openInvites(Player player)` | `void` | private |
| `openFlags(Player player)` | `void` | public |
| `openColor(Player player)` | `void` | private |
| `openDisband(Player player)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `handleMainClick(Player player, int slot)` | `void` | private |
| `handleMembersClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleMemberManageClick(Player player, int slot)` | `void` | private |
| `handleClaimsClick(Player player, int slot)` | `void` | private |
| `handleHomeClick(Player player, int slot)` | `void` | private |
| `handleInviteClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleColorClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleFlagsClick(Player player, ItemStack clicked, int slot)` | `void` | private |
| `handleDisbandClick(Player player, int slot)` | `void` | private |
| `canKickFromGui(Player actor, UUID target, ClanData clan)` | `boolean` | private |
| `playerHead(UUID uuid, ClanData clan)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `colorItem(Material material, String name, int color)` | `ItemStack` | private |
| `flagItem(ClanFlag flag, ClanData clan)` | `ItemStack` | private |
| `fill(Inventory inv)` | `void` | private |
| `getUuidFromItem(ItemStack item)` | `UUID` | private |
| `getFlagFromItem(ItemStack item)` | `ClanFlag` | private |
| `getColor(Material material)` | `Integer` | private |
| `isClanGui(String title)` | `boolean` | private |
| `roleWeight(ClanRole role)` | `int` | private |
| `prettyRole(ClanRole role)` | `String` | private |
| `roleColor(ClanRole role)` | `String` | private |
| `getName(UUID uuid)` | `String` | private |
| `notifyOnline(UUID uuid, String message)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
