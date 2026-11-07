# RarityApplier — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/RarityApplier.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/RarityApplier.java` · **Package:** `ItemHandlers` · **Lines:** 1130.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `NAME_RNG` | `Random` | `new Random()` |

## Persistent data keys

| PDC key |
| --- |
| `rarity` |
| `crafter` |
| `crafter_name` |
| `craft_level` |
| `tool_speed_bonus` |
| `power_level` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `apply(ItemStack item, org.bukkit.entity.Player player, SkillType skill)` | `void` | public |
| `applyForced(ItemStack item, Rarity rarity, String sourceName)` | `void` | public |
| `buildItem(ItemStack item, ItemMeta meta, Rarity rarity, String crafterName, String crafterUuid, int craftLevel)` | `void` | private |
| `getRarityPrefix(Rarity rarity)` | `String` | private |
| `getCleanItemName(Material material)` | `String` | private |
| `removeLevelCraftAttributes(ItemMeta meta)` | `void` | private |
| `safeRemove(ItemMeta meta, Attribute attribute)` | `void` | private |
| `applyStats(ItemStack item, ItemMeta meta, Rarity rarity)` | `void` | private |
| `getMaxHealthAttribute()` | `Attribute` | private |
| `getMovementSpeedAttribute()` | `Attribute` | private |
| `getFallDamageMultiplierAttribute()` | `Attribute` | private |
| `addAttribute(ItemMeta meta, String key, Attribute attribute, double amount, AttributeModifier.Operation operation, EquipmentSlotGroup slot)` | `void` | private |
| `getMiningEfficiencyAttribute()` | `Attribute` | private |
| `getBlockBreakSpeedAttribute()` | `Attribute` | private |
| `getAttribute(String name)` | `Attribute` | private |
| `calculatePower(Material material, Rarity rarity)` | `int` | private |
| `getMaterialPower(Material material)` | `int` | private |
| `getShieldArmorBonus(Rarity rarity)` | `double` | private |
| `getShieldToughnessBonus(Rarity rarity)` | `double` | private |
| `getShieldHealthBonus(Rarity rarity)` | `double` | private |
| `getShieldKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getElytraArmorBonus(Rarity rarity)` | `double` | private |
| `getElytraToughnessBonus(Rarity rarity)` | `double` | private |
| `getElytraHealthBonus(Rarity rarity)` | `double` | private |
| `getElytraKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getElytraMovementSpeedBonus(Rarity rarity)` | `double` | private |
| `getElytraFallDamageReduction(Rarity rarity)` | `double` | private |
| `getRarityPower(Rarity rarity)` | `int` | private |
| `getToolSpeedBonus(Rarity rarity)` | `double` | private |
| `isToolArmorOrWeapon(Material material)` | `boolean` | private |
| `isShield(Material material)` | `boolean` | private |
| `isElytra(Material material)` | `boolean` | private |
| `isWeapon(Material material)` | `boolean` | private |
| `isTool(Material material)` | `boolean` | private |
| `isArmor(Material material)` | `boolean` | private |
| `getVanillaWeaponDamage(Material material)` | `double` | private |
| `getVanillaAttackSpeed(Material material)` | `double` | private |
| `getVanillaArmor(Material material)` | `double` | private |
| `getVanillaArmorToughness(Material material)` | `double` | private |
| `getMaterialWeaponBonus(Material material)` | `double` | private |
| `getMaterialArmorBonus(Material material)` | `double` | private |
| `getMaterialArmorToughnessBonus(Material material)` | `double` | private |
| `getRarityArmorToughnessBonus(Rarity rarity)` | `double` | private |
| `getMaterialArmorHealthBonus(Material material)` | `double` | private |
| `getRarityArmorHealthBonus(Rarity rarity)` | `double` | private |
| `getMaterialKnockbackResistanceBonus(Material material)` | `double` | private |
| `getRarityKnockbackResistanceBonus(Rarity rarity)` | `double` | private |
| `getArmorSlotGroup(String name)` | `EquipmentSlotGroup` | private |
| `prettify(String raw)` | `String` | private |
| `getWeaponDamage(ItemStack item)` | `double` | public |
| `getItemPower(ItemStack item)` | `int` | public |
| `getEffectiveness(org.bukkit.entity.Player player, ItemStack item)` | `double` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Utils.CombatUtil` |
| `Utils.ItemLoreManager` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
