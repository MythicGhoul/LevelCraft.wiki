# AdminItemsGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/AdminGUI/AdminItemsGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/AdminGUI/AdminItemsGUI.java` · **Package:** `AdminGUI` · **Lines:** 370.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE_MAIN` | `String` | `"Admin » Items"` |
| `TITLE_GEAR` | `String` | `"Admin » Rarity Gear"` |
| `TITLE_MISC` | `String` | `"Admin » Misc Items"` |
| `TITLE_BOMBS` | `String` | `"Admin » Bombs"` |
| `TITLE_FURNACES` | `String` | `"Admin » Furnaces"` |
| `SIZE` | `int` | `54` |
| `PER_PAGE` | `int` | `28` |
| `BOMB_IDS` | `List<String>` | `List.of("ember", "blazefury", "inferno", "aetherburst", "cataclysm", "ragnarok")` |
| `FURNACE_IDS` | `List<String>` | `List.of("reinforced", "tempered", "runic", "infernal", "mythic")` |

## Persistent data keys

| PDC key |
| --- |
| `admin_items_action` |
| `admin_items_value` |
| `admin_items_page` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setMainPanelGUI(AdminMainPanelGUI mainPanelGUI)` | `void` | public |
| `open(Player admin)` | `void` | public |
| `openGear(Player admin, int page)` | `void` | public |
| `openMisc(Player admin, int page)` | `void` | public |
| `openBombs(Player admin, int page)` | `void` | public |
| `openFurnaces(Player admin, int page)` | `void` | public |
| `openSimpleList(Player admin, String title, String kind, List<String> ids, Material icon, int page)` | `void` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getConvertibleGear()` | `List<String>` | private |
| `rarityButton(Rarity rarity, boolean selected)` | `ItemStack` | private |
| `gearButton(String id, Rarity rarity, Player target)` | `ItemStack` | private |
| `valueButton(String kind, String id, Material material, Player target)` | `ItemStack` | private |
| `miscIcon(String id)` | `Material` | private |
| `pageButton(int page)` | `ItemStack` | private |
| `base(String title)` | `Inventory` | private |
| `getTarget(Player admin)` | `Player` | private |
| `pretty(String id)` | `String` | private |
| `actionButton(String action, Material material, String name, String... lore)` | `ItemStack` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `filler()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.Rarity` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
