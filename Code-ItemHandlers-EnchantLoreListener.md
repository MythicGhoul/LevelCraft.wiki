# EnchantLoreListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/EnchantLoreListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/EnchantLoreListener.java` · **Package:** `ItemHandlers` · **Lines:** 111.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onEnchant` | `EnchantItemEvent` |
| `onPrepareAnvil` | `PrepareAnvilEvent` |
| `onInventoryClick` | `InventoryClickEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onEnchant(EnchantItemEvent event)` | `void` | public |
| `onPrepareAnvil(PrepareAnvilEvent event)` | `void` | public |
| `onInventoryClick(InventoryClickEvent event)` | `void` | public |
| `refreshPlayerItems(Player player)` | `void` | private |
| `updateItem(ItemStack item)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
