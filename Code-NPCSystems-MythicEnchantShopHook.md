# MythicEnchantShopHook — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/MythicEnchantShopHook.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/MythicEnchantShopHook.java` · **Package:** `NPCSystems` · **Lines:** 184.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `custom_book_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `isAvailable()` | `boolean` | public |
| `createShopBooks()` | `List<ShopBook>` | public |
| `detectBookRarity(ItemStack item)` | `String` | public |
| `invoke(Object target, String method)` | `Object` | private |
| `enumName(Object value)` | `String` | private |
| `isSupportedRarity(String rarity)` | `boolean` | private |
| `stringValue(Object value)` | `String` | private |
| `intValue(Object value, int fallback)` | `int` | private |
| `booleanValue(Object value)` | `boolean` | private |
| `logUnavailableOnce(String message)` | `void` | private |
| `getRarity()` | `String` | public |
| `getItem()` | `ItemStack` | public |
| `getLevel()` | `int` | public |
| `isTreasure()` | `boolean` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
