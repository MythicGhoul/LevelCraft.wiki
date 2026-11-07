# TieredFurnaceItems — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Furnaces/TieredFurnaceItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Furnaces/TieredFurnaceItems.java` · **Package:** `Furnaces` · **Lines:** 87.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `levelcraft_tiered_furnace` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getTierKey(JavaPlugin plugin)` | `NamespacedKey` | public |
| `create(JavaPlugin plugin, TieredFurnaceTier tier)` | `ItemStack` | public |
| `getTier(JavaPlugin plugin, ItemStack item)` | `TieredFurnaceTier` | public |
| `isTieredFurnace(JavaPlugin plugin, ItemStack item)` | `boolean` | public |
| `getSpeedText(TieredFurnaceTier tier)` | `String` | private |
| `toRoman(int number)` | `String` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
