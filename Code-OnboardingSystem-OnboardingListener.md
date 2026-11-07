# OnboardingListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/OnboardingSystem/OnboardingListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/OnboardingSystem/OnboardingListener.java` · **Package:** `OnboardingSystem` · **Lines:** 154.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onMove` | `PlayerMoveEvent` |
| `onTeleport` | `PlayerTeleportEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onMove(PlayerMoveEvent event)` | `void` | public |
| `onTeleport(PlayerTeleportEvent event)` | `void` | public |
| `handleMovement(PlayerMoveEvent event)` | `void` | private |
| `blockExit(PlayerMoveEvent event, Player player, AreaType area)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `OnboardingSystem.OnboardingManager.AreaType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
