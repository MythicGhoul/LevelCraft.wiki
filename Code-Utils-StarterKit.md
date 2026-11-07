# StarterKit — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/StarterKit.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/StarterKit.java` · **Package:** `Utils` · **Lines:** 170.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onFirstJoin` | `PlayerJoinEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onFirstJoin(PlayerJoinEvent event)` | `void` | public |
| `giveStarterKit(Main plugin, Player player)` | `void` | public |
| `createUncommon(Main plugin, Material material, String starterName)` | `ItemStack` | private |
| `equipHelmet(Player player, ItemStack newItem)` | `void` | private |
| `equipChestplate(Player player, ItemStack newItem)` | `void` | private |
| `equipLeggings(Player player, ItemStack newItem)` | `void` | private |
| `equipBoots(Player player, ItemStack newItem)` | `void` | private |
| `give(Player player, ItemStack item)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
