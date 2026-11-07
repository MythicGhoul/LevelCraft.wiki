# ItemLoreManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/ItemLoreManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/ItemLoreManager.java` · **Package:** `Utils` · **Lines:** 1285.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `FORMAT` | `DecimalFormat` | `new DecimalFormat("#.##")` |

## Persistent data keys

| PDC key |
| --- |
| `power_level` |
| `tool_speed_bonus` |
| `rarity` |
| `crafter_name` |
| `crafter` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `updateLore(ItemStack item, Main plugin)` | `void` | public |
| `appendArmorLore(List<String> lore, Material material, Rarity rarity)` | `void` | private |
| `appendShieldLore(List<String> lore, Rarity rarity)` | `void` | private |
| `appendElytraLore(List<String> lore, Rarity rarity)` | `void` | private |
| `appendSocketBonusSummary(List<String> lore, ItemStack item, Main plugin)` | `void` | private |
| `addPercentLine(List<String> lore, String color, String name, double value)` | `void` | private |
| `addFlatLine(List<String> lore, String color, String name, double value)` | `void` | private |
| `getRarity(ItemMeta meta, Main plugin)` | `Rarity` | private |
| `getCrafterName(ItemMeta meta, Main plugin)` | `String` | private |
| `isWeapon(ItemStack item)` | `boolean` | private |
| `isTool(ItemStack item)` | `boolean` | private |
| `isArmor(ItemStack item)` | `boolean` | private |
| `isShield(ItemStack item)` | `boolean` | private |
| `isElytra(ItemStack item)` | `boolean` | private |
| `getVanillaWeaponDamage(Material material)` | `double` | private |
| `getMaterialWeaponBonus(Material material)` | `double` | private |
| `getVanillaArmor(Material material)` | `double` | private |
| `getVanillaArmorToughness(Material material)` | `double` | private |
| `getMaterialArmorBonus(Material material)` | `double` | private |
| `getMaterialArmorToughnessBonus(Material material)` | `double` | private |
| `getMaterialArmorHealthBonus(Material material)` | `double` | private |
| `getMaterialKnockbackResistanceBonus(Material material)` | `double` | private |
| `getRarityArmorToughnessBonus(Rarity rarity)` | `double` | private |
| `getRarityArmorHealthBonus(Rarity rarity)` | `double` | private |
| `getRarityKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getShieldArmorBonus(Rarity rarity)` | `double` | private |
| `getShieldToughnessBonus(Rarity rarity)` | `double` | private |
| `getShieldHealthBonus(Rarity rarity)` | `double` | private |
| `getShieldKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getShieldDurabilitySavePercent(Rarity rarity)` | `double` | private |
| `getElytraArmorBonus(Rarity rarity)` | `double` | private |
| `getElytraToughnessBonus(Rarity rarity)` | `double` | private |
| `getElytraHealthBonus(Rarity rarity)` | `double` | private |
| `getElytraKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getElytraMovementSpeedBonus(Rarity rarity)` | `double` | private |
| `getElytraFallDamageReduction(Rarity rarity)` | `double` | private |
| `getElytraDurabilitySavePercent(Rarity rarity)` | `double` | private |
| `formatDouble(double value)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.Rarity` |
| `SocketSystem.GemType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
