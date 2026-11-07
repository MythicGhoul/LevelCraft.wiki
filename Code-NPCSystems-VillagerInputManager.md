# VillagerInputManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerInputManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerInputManager.java` · **Package:** `NPCSystems` · **Lines:** 63.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onChat` | `AsyncPlayerChatEvent` |
| `onQuit` | `PlayerQuitEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `request(Player player, String prompt, Consumer<String> handler, Runnable onCancel)` | `void` | public |
| `isWaiting(Player player)` | `boolean` | public |
| `onChat(AsyncPlayerChatEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `PendingInput(Consumer<String> handler, Runnable onCancel)` | `record` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
