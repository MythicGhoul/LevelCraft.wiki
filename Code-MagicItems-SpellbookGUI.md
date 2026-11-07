# SpellbookGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/SpellbookGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/SpellbookGUI.java` · **Package:** `MagicItems` · **Lines:** 600.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSpellbookCommand` | `PlayerCommandPreprocessEvent` |
| `onSpellbookClick` | `InventoryClickEvent` |
| `onSpellbookDrag` | `InventoryDragEvent` |
| `onSpellbookClose` | `InventoryCloseEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TITLE` | `String` | `"✦ Spellbook ✦"` |
| `INVENTORY_SIZE` | `int` | `54` |
| `SPELLS_PER_PAGE` | `int` | `45` |
| `PREVIOUS_PAGE_SLOT` | `int` | `45` |
| `LOADOUT_START_SLOT` | `int` | `46` |
| `NEXT_PAGE_SLOT` | `int` | `52` |
| `BACK_OR_CLOSE_SLOT` | `int` | `53` |
| `SLOT_NAMES` | `String[]` | `{ "I", "II", "III", "IV", "V", "VI" }` |
| `SCHOOL_BY_SLOT` | `Map<Integer, String>` | `new LinkedHashMap<>()` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onSpellbookCommand(PlayerCommandPreprocessEvent event)` | `void` | public |
| `open(Player player)` | `void` | public |
| `onSpellbookClick(InventoryClickEvent event)` | `void` | public |
| `onSpellbookDrag(InventoryDragEvent event)` | `void` | public |
| `onSpellbookClose(InventoryCloseEvent event)` | `void` | public |
| `changePage(Player player, Inventory inventory, int requestedPage)` | `void` | private |
| `clampPage(Player player, int requestedPage, String school)` | `int` | private |
| `render(Player player, Inventory inventory)` | `void` | private |
| `renderSchoolBrowser(Player player, Inventory inventory)` | `void` | private |
| `renderSchoolSpells(Player player, Inventory inventory, String school)` | `void` | private |
| `renderLoadout(Player player, Inventory inventory)` | `void` | private |
| `createSchoolIcon(Player player, String school)` | `ItemStack` | private |
| `createSpellIcon(Player player, SpellData spell, List<String> loadout, String pending)` | `ItemStack` | private |
| `createLoadoutIcon(Player player, int slot, String spellId, String pending)` | `ItemStack` | private |
| `createButton(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `createLabel(Material material, String name, String... loreLines)` | `ItemStack` | private |
| `fillMainArea(Inventory inventory)` | `void` | private |
| `getKnownSpells(Player player, String school)` | `List<SpellData>` | private |
| `selectedHeldSpell(Player player)` | `String` | private |
| `syncHeldWand(Player player)` | `void` | private |
| `isSpellbook(Player player, String title)` | `boolean` | private |
| `indexOfIgnoreCase(List<String> values, String target)` | `int` | private |
| `materialForSchool(String school)` | `Material` | private |
| `schoolColor(String school)` | `String` | private |
| `schoolDescription(String school)` | `String` | private |
| `tierColor(SpellData spell)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
