# EnchantLoreUtil — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/EnchantLoreUtil.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/EnchantLoreUtil.java` · **Package:** `ItemHandlers` · **Lines:** 284.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `applyCustomEnchantLore(ItemStack item, Main plugin)` | `void` | public |
| `getAllEnchantments(ItemMeta meta)` | `Map<Enchantment, Integer>` | private |
| `isEnchantLoreLine(String line)` | `boolean` | private |
| `hasLevelSuffix(String lower)` | `boolean` | private |
| `getKnownEnchantNames()` | `List<String>` | private |
| `trimBlankEdges(List<String> lore)` | `void` | private |
| `isBlank(String line)` | `boolean` | private |
| `formatEnchant(Enchantment enchant, int level)` | `String` | private |
| `getStyledName(String key)` | `String` | private |
| `prettify(String key)` | `String` | private |
| `toRoman(int number)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
