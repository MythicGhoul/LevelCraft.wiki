# TransmutationValueService — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationValueService.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationValueService.java` · **Package:** `TransmutationSystem` · **Lines:** 653.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `DEFAULT_VANILLA_VALUE` | `long` | `1L` |
| `CUSTOM_BREAKDOWN_MINIMUM` | `long` | `100L` |
| `CUSTOM_MINIMUM_CREATION_COST` | `long` | `20_000L` |
| `CUSTOM_CREATION_MULTIPLIER` | `double` | `3.00D` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |
| `power_level` |
| `lc_custom_trade_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `resolve(ItemStack source)` | `ResolvedTransmutationItem` | public |
| `breakdownValue(ItemStack source, ResolvedTransmutationItem resolved)` | `long` | public |
| `creationCost(ResolvedTransmutationItem resolved)` | `long` | public |
| `playerSoulRawValue()` | `long` | public |
| `playerSoulBreakdownValue()` | `long` | public |
| `playerSoulCreationCost()` | `long` | public |
| `resolveGem(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolveCore(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolvePhysicalSoul(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolveWand(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolveRarityGear(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolveVanilla(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `vanillaRawValue(Material material)` | `long` | private |
| `multipliedVanilla(Material component, int amount)` | `long` | private |
| `dividedVanilla(Material component, int amount)` | `long` | private |
| `netheriteUpgradeValue(Material diamondVersion)` | `long` | private |
| `craftedEquipmentValue(Material material)` | `long` | private |
| `equipmentIngredientCount(String name)` | `int` | private |
| `equipmentComponent(String name)` | `Material` | private |
| `safeBlueprintSnapshot(ItemStack source)` | `ItemStack` | private |
| `safeMultiply(long a, long b)` | `long` | private |
| `safeAdd(long a, long b)` | `long` | private |
| `resolveTieredFurnace(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `resolveMisc(ItemStack item)` | `ResolvedTransmutationItem` | private |
| `discoverMiscFactories()` | `void` | private |
| `addPrototype(Method method, int tier, String configId)` | `void` | private |
| `applyRarityAndPower(long base, Rarity rarity, int power)` | `long` | private |
| `getRarity(ItemStack item)` | `Rarity` | private |
| `getPower(ItemStack item)` | `int` | private |
| `gearBaseValue(Material material)` | `long` | private |
| `isGearMaterial(Material material)` | `boolean` | private |
| `durabilityFactor(ItemStack item)` | `double` | private |
| `similarNormalized(ItemStack a, ItemStack b)` | `boolean` | private |
| `normalize(ItemStack item)` | `ItemStack` | private |
| `getDisplayName(ItemStack item, String fallback)` | `String` | private |
| `defaultCoreValue(Rarity rarity)` | `long` | private |
| `prettify(String raw)` | `String` | private |
| `create()` | `ItemStack` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ForgeSystem.ForgeCoreItems` |
| `Furnaces.TieredFurnaceItems` |
| `Furnaces.TieredFurnaceTier` |
| `ItemHandlers.MiscItems` |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `MagicItems.WandManager` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `SoulSystem.SoulType` |
| `SoulSystem.SoulsManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
