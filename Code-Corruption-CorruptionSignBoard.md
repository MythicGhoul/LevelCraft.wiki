# CorruptionSignBoard — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionSignBoard.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionSignBoard.java` · **Package:** `Corruption` · **Lines:** 471.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_SIGN_SLOTS` | `int` | `10` |

## Configuration paths read directly

| Path |
| --- |
| `Settings.Refresh-Seconds` |
| `Settings.Max-Slots` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `load()` | `void` | public |
| `save()` | `void` | public |
| `getRefreshSeconds()` | `int` | public |
| `getMaxSlots()` | `int` | public |
| `handleCommand(CommandSender sender, String[] args)` | `boolean` | public |
| `tabComplete(String[] args)` | `List<String>` | public |
| `refreshSigns()` | `void` | public |
| `getSortedActiveCorruptions()` | `List<CorruptionData>` | private |
| `writeCorruptionSign(Sign sign, CorruptionData data)` | `void` | private |
| `writeEmptySign(Sign sign, int slot)` | `void` | private |
| `formatShortName(String id)` | `String` | private |
| `fitSignLine(String input, int maxVisibleChars)` | `String` | private |
| `visibleLength(String input)` | `int` | private |
| `setSign(int slot, Location location)` | `void` | private |
| `clearSign(int slot)` | `void` | private |
| `getSignLocation(int slot)` | `Location` | private |
| `parseSlot(String input)` | `int` | private |
| `sendHelp(CommandSender sender)` | `void` | private |
| `sendSignList(CommandSender sender)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
