# AdminMagicGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminMagicGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminMagicGUI.java` · **Package:** `AdminGUI` · **Lines:** 191.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » Magic"` |
| `SIZE` | `int` | `54` |
| `PER_PAGE` | `int` | `28` |

## Persistent data keys

| PDC key |
| --- |
| `admin_magic_spell` |
| `admin_magic_action` |
| `admin_magic_page` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin, int page)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getTarget(Player admin)` | `Player` | private |
| `spellButton(SpellData spell, Player target)` | `ItemStack` | private |
| `pageButton(String name, int page)` | `ItemStack` | private |
| `actionButton(String action, Material material, String name, String... lore)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `MagicItems.SpellData` |
| `MagicItems.SpellRegistry` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
