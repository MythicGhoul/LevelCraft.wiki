# ForgeStructureListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ForgeSystem/ForgeStructureListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ForgeSystem/ForgeStructureListener.java` · **Package:** `ForgeSystem` · **Lines:** 256.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onForgeInteract` | `PlayerInteractEvent` |

## Persistent data keys

| PDC key |
| --- |
| `arcane_forge` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onForgeInteract(PlayerInteractEvent event)` | `void` | public |
| `isArcaneForge(Block block)` | `boolean` | private |
| `tagArcaneForge(Block block)` | `void` | private |
| `isValidArcaneForge(Block furnace)` | `boolean` | private |
| `hasNearbyAmethystCluster(Block furnace)` | `boolean` | private |
| `countNearbyMagma(Block furnace)` | `int` | private |
| `countNearbyNetherFrame(Block furnace)` | `int` | private |
| `isAmethystCluster(Material mat)` | `boolean` | private |
| `isNetherFrame(Material mat)` | `boolean` | private |
| `playForgeParticles(Location loc)` | `void` | private |
| `sendCooldownMessage(Player player)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
