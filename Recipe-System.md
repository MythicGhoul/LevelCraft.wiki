# Custom Recipes and Craftable Items

Several LevelCraft items use custom Bukkit shaped recipes, plus post-crafting metadata handlers for items that need rarity or item data assignment.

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

[← Wiki home](Home) · [Browse all features](All-Pages)
