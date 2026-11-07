# AdminExpCrystalsGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminExpCrystalsGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminExpCrystalsGUI.java` · **Package:** `AdminGUI` · **Lines:** 137.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"Admin » EXP Crystals"` |
| `SLOTS` | `int[]` | `{10,11,12,13,14,15,16,20,21,22,23}` |

## Persistent data keys

| PDC key |
| --- |
| `admin_exp_crystal_action` |
| `admin_exp_crystal_skill` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI gui)` | `void` | public |
| `open(Player admin)` | `void` | public |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getTarget(Player admin)` | `Player` | private |
| `button(String action, Material material, String title, String... lore)` | `ItemStack` | private |
| `item(Material material, String title, String... lore)` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
