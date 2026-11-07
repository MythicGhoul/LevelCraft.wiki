# CorruptionCoreWeapons — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/CorruptionCoreWeapons.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/CorruptionCoreWeapons.java` · **Package:** `ItemHandlers` · **Lines:** 734.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CORE_RARITY` | `Rarity` | `Rarity.VOIDTOUCHED` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Core-Rewards.Weapon-Weights.Voidrend-Blade` |
| `Corruption.Core-Rewards.Weapon-Weights.Blightreaper-Axe` |
| `Corruption.Core-Rewards.Weapon-Weights.Soulpiercer-Bow` |
| `Corruption.Core-Rewards.Weapon-Weights.Voidscatter-Crossbow` |
| `Corruption.Core-Rewards.Weapon-Weights.Riftbreaker-Mace` |
| `Corruption.Core-Rewards.Weapon-Weights.Abyssal-Trident` |
| `Corruption.Core-Rewards.Armor-Weights.Voidtouched-Helmet` |
| `Corruption.Core-Rewards.Armor-Weights.Voidtouched-Chestplate` |
| `Corruption.Core-Rewards.Armor-Weights.Voidtouched-Leggings` |
| `Corruption.Core-Rewards.Armor-Weights.Voidtouched-Boots` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `key(Main plugin, String name)` | `NamespacedKey` | private |
| `createRandomCoreWeapon(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createAllCoreWeapons(Main plugin, int coreLevel)` | `List<ItemStack>` | public |
| `createWeaponById(Main plugin, String id, int coreLevel)` | `ItemStack` | private |
| `WeightedCoreWeapon(String id, int weight)` | `record` | private |
| `EnchantData(Enchantment enchantment, int level)` | `record` | private |
| `createVoidrendBlade(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createBlightreaperAxe(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createSoulpiercerBow(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createVoidscatterCrossbow(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createRiftbreakerMace(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createAbyssalTrident(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createVoidtouchedHelmet(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createVoidtouchedChestplate(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createVoidtouchedLeggings(Main plugin, int coreLevel)` | `ItemStack` | public |
| `createVoidtouchedBoots(Main plugin, int coreLevel)` | `ItemStack` | public |
| `buildCoreArmour(Main plugin, Material material, String armourId, int coreLevel, String displayName, String flavourLine, List<EnchantData> enchants)` | `ItemStack` | private |
| `applyCoreArmourData(Main plugin, ItemMeta meta, String armourId, Material material, int coreLevel)` | `void` | private |
| `buildCoreWeapon(Main plugin, Material material, String weaponId, int coreLevel, String displayName, String passiveHeader, List<String> passiveLines, String flavourLine, List...)` | `ItemStack` | private |
| `applyCoreStats(ItemMeta meta, Material material, int coreLevel)` | `void` | private |
| `buildLevelCraftLore(Material mat, int coreLevel, String passiveHeader, List<String> passiveLines, String flavourLine)` | `List<String>` | private |
| `formatNumber(double value)` | `String` | private |
| `applyCoreWeaponData(Main plugin, ItemMeta meta, String weaponId, Material material, int coreLevel)` | `void` | private |
| `getFinalDamage(Material mat, int coreLevel)` | `double` | private |
| `getCoreDifficultyDamageMultiplier(int coreLevel)` | `double` | private |
| `calculatePower(Material mat, int coreLevel)` | `int` | private |
| `getCoreDifficultyPowerBonus(int coreLevel)` | `int` | private |
| `getCoreDifficultyEnchantBonus(int coreLevel)` | `int` | private |
| `scaleEnchantLevel(int baseLevel, int bonus)` | `int` | private |
| `getRarityPower(Rarity rarity)` | `int` | private |
| `getMaterialPower(Material mat)` | `int` | private |
| `getVanillaWeaponDamage(Material mat)` | `double` | private |
| `getVanillaAttackSpeed(Material mat)` | `double` | private |
| `getMaterialWeaponBonus(Material mat)` | `double` | private |
| `clampCoreLevel(int coreLevel)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
