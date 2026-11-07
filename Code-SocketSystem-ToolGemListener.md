# ToolGemListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SocketSystem/ToolGemListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/SocketSystem/ToolGemListener.java` · **Package:** `SocketSystem` · **Lines:** 217.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onToolDamage` | `PlayerItemDamageEvent` |
| `onBlockDrops` | `BlockDropItemEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onToolDamage(PlayerItemDamageEvent event)` | `void` | public |
| `onBlockDrops(BlockDropItemEvent event)` | `void` | public |
| `handleAutoSmelt(BlockDropItemEvent event, ItemStack tool, Material brokenType)` | `void` | private |
| `handleBonusDrops(BlockDropItemEvent event, ItemStack tool, Material brokenType)` | `void` | private |
| `getSmeltedMaterial(Material material)` | `Material` | private |
| `isSupportedResourceBlock(Material material)` | `boolean` | private |
| `isOreBlock(Material material)` | `boolean` | private |
| `isLogBlock(Material material)` | `boolean` | private |
| `isExcavationBlock(Material material)` | `boolean` | private |
| `isCropBlock(Material material)` | `boolean` | private |
| `hasSilkTouch(ItemStack item)` | `boolean` | private |
| `isPickaxe(ItemStack item)` | `boolean` | private |
| `isAxe(ItemStack item)` | `boolean` | private |
| `isShovel(ItemStack item)` | `boolean` | private |
| `isHoe(ItemStack item)` | `boolean` | private |
| `roll(double chance)` | `boolean` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
