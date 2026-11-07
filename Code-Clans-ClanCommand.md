# ClanCommand — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanCommand.java` · **Package:** `Clans` · **Lines:** 698.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Prefix` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `colour(String msg)` | `String` | private |
| `prefix()` | `String` | private |
| `hasPerm(Player player, String permission)` | `boolean` | private |
| `onCommand(CommandSender sender, Command cmd, String label, String[] args)` | `boolean` | public |
| `sendHelp(Player player)` | `void` | private |
| `onTabComplete(CommandSender sender, Command cmd, String label, String[] args)` | `List<String>` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
