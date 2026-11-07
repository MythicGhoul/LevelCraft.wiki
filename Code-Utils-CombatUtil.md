# CombatUtil — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/CombatUtil.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/CombatUtil.java` · **Package:** `Utils` · **Lines:** 300.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_LEVEL` | `int` | `50` |
| `BASE_HEALTH` | `double` | `20.0` |
| `MAX_TOTAL_HEALTH` | `double` | `350.0` |
| `HEALTH_PER_LEVEL` | `double` | `(MAX_TOTAL_HEALTH - BASE_HEALTH) / MAX_LEVEL` |
| `DEFAULT_HEART_DISPLAY` | `double` | `20.0` |
| `DEFAULT_SPEED` | `double` | `0.1` |
| `MIN_ITEM_EFFECTIVENESS` | `double` | `0.25` |
| `MAX_ARMOR_DAMAGE_PENALTY` | `double` | `1.75` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getDamageBonus(Player player)` | `double` | public |
| `getHealthBonus(Player player)` | `double` | public |
| `getMaxHealth(Player player)` | `double` | public |
| `getCharacterPower(Player player)` | `int` | public |
| `getCharacterPower(Player player, ItemStack ignoredItem)` | `int` | public |
| `getEquippedGearPower(Player player)` | `int` | public |
| `getEquippedGearPower(Player player, ItemStack ignoredItem)` | `int` | public |
| `getItemPowerForCharacterPower(ItemStack item, ItemStack ignoredItem)` | `int` | private |
| `isIgnoredItem(ItemStack item, ItemStack ignoredItem)` | `boolean` | private |
| `getSafeItemPower(ItemStack item)` | `int` | public |
| `getPowerEffectiveness(Player player, ItemStack item)` | `double` | public |
| `getPowerMissing(Player player, ItemStack item)` | `int` | public |
| `getArmorPowerEffectiveness(Player player)` | `double` | public |
| `getUnderpoweredArmorDamageMultiplier(Player player)` | `double` | public |
| `applyDefaultHeartView(Player player)` | `void` | public |
| `resetAttributes(Player player)` | `void` | public |
| `getDamageBonusFromLevel(int level)` | `double` | public |
| `getHealthBonusFromLevel(int level)` | `double` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.RarityApplier` |
| `PrestigeSystem.PrestigeManager` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
