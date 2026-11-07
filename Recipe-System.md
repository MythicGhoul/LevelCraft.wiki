# Custom Recipes and Craftable Items

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/* / src/Furnaces/*` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Several LevelCraft items use custom Bukkit shaped recipes, plus post-crafting metadata handlers for items that need rarity or PDC assignment.

## Recipe handlers

| Java implementation | Shaped recipe calls | Shapeless calls |
| --- | --- | --- |
| src/MagicItems/WandRecipes.java | 1 | 0 |
| src/ItemHandlers/ScytheRecipes.java | 1 | 0 |
| src/ItemHandlers/ChainmailRecipes.java | 6 | 0 |
| src/Furnaces/TieredFurnaceRecipes.java | 5 | 0 |

[Full 14-recipe grid and recycling catalogue](Custom-Recipes). Individual recipes (where implemented) are documented on [Scythes](Scythes), [Mana and Wands](Mana-and-Wands), [Furnaces](Tiered-Furnaces) and [Transmutation](Transmutation-and-Aether).

**Note:** third-party recipe viewers and resource packs may show the result correctly only after item metadata has been applied on the craft event.

[Item catalogue](Misc-Custom-Items)

---

[← Wiki home](Home) · [All pages](All-Pages)
