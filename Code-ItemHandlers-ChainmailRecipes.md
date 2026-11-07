# ChainmailRecipes — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/ChainmailRecipes.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/ChainmailRecipes.java` · **Package:** `ItemHandlers` · **Lines:** 343.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `REFUND_PERCENT` | `double` | `0.60` |

## Persistent data keys

| PDC key |
| --- |
| `chainmail_helmet` |
| `charcoal_block` |
| `endgame_elytra` |
| `chainmail_chestplate` |
| `chainmail_leggings` |
| `chainmail_boots` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `registerRecipes()` | `void` | public |
| `unregisterRecipes()` | `void` | public |
| `registerChainmailHelmet()` | `void` | private |
| `registerCharcoalToCoalBlock()` | `void` | private |
| `registerEndGameElytraRecipe()` | `void` | private |
| `registerChainmailChestplate()` | `void` | private |
| `registerChainmailLeggings()` | `void` | private |
| `registerChainmailBoots()` | `void` | private |
| `registerRottenFleshToLeather()` | `void` | private |
| `registerGearRecyclingRecipes()` | `void` | private |
| `registerCopperRecyclingRecipes()` | `void` | private |
| `registerIronRecyclingRecipes()` | `void` | private |
| `registerGoldRecyclingRecipes()` | `void` | private |
| `registerDiamondRecyclingRecipes()` | `void` | private |
| `registerNetheriteRecyclingRecipes()` | `void` | private |
| `registerGearRecycleIfExists(String id, String inputMaterialName, Material output, int originalMaterialCost)` | `void` | private |
| `registerGearRecycle(String id, Material input, Material output, int originalMaterialCost)` | `void` | private |
| `getRefundAmount(int originalMaterialCost)` | `int` | private |
| `registerFurnaceRecipe(String id, Material input, Material output, int amount, float exp, int cookTime)` | `void` | private |
| `removeVanillaGearSmeltingRecipes()` | `void` | private |
| `removeMinecraftRecipe(String key)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
