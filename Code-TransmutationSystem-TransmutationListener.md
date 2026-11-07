# TransmutationListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationListener.java` · **Package:** `TransmutationSystem` · **Lines:** 314.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPlace` | `BlockPlaceEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onBlockExplosion` | `BlockExplodeEvent` |
| `onEntityExplosion` | `EntityExplodeEvent` |
| `onOpen` | `PlayerInteractEvent` |
| `onClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |
| `onPluginDisable` | `PluginDisableEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onPlace(BlockPlaceEvent event)` | `void` | public |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onBlockExplosion(BlockExplodeEvent event)` | `void` | public |
| `onEntityExplosion(EntityExplodeEvent event)` | `void` | public |
| `onOpen(PlayerInteractEvent event)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `onPluginDisable(PluginDisableEvent event)` | `void` | public |
| `openMatterBuffer(Player player, TransmutationHolder holder)` | `void` | private |
| `migrateLegacyBarrel(Block block)` | `void` | private |
| `returnSlot(Player player, Inventory inv, int slot)` | `void` | private |
| `startParticles()` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
