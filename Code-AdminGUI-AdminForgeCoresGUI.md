# AdminForgeCoresGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminForgeCoresGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminForgeCoresGUI.java` · **Package:** `AdminGUI` · **Lines:** 332.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Forge Cores"` |
| `SIZE` | `int` | `54` |

## Persistent data keys

| PDC key |
| --- |
| `admin_forge_core_action` |
| `admin_forge_core_rarity` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getTarget(Player admin)` | `Player` | private |
| `giveForgeCore(Player admin, Player target, Rarity rarity, int amount)` | `void` | private |
| `createForgeCoreItem(Rarity rarity)` | `ItemStack` | private |
| `header(Player target)` | `ItemStack` | private |
| `forgeCoreButton(Rarity rarity, Player target)` | `ItemStack` | private |
| `getCmdText(Rarity rarity)` | `String` | private |
| `getCoreDisplayName(Rarity rarity)` | `String` | private |
| `actionButton(String action, Material material, String name, String... loreLines)` | `ItemStack` | private |
| `item(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ForgeSystem.ForgeCoreItems` |
| `ItemHandlers.Rarity` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
