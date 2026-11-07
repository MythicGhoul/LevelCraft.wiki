# Sorcery — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Sorcery.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Sorcery.java` · **Package:** `PlayerSkills` · **Lines:** 887.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onRuneCraft` | `CraftItemEvent` |
| `onRuneUse` | `PlayerInteractEvent` |
| `onEnchantingTable` | `EnchantItemEvent` |
| `onAnvilEnchantTake` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `ENCHANT_TABLE_BASE_XP` | `int` | `8` |
| `ENCHANT_TABLE_XP_PER_LEVEL_COST` | `int` | `4` |
| `ENCHANT_TABLE_ENCHANT_BONUS` | `int` | `4` |
| `ANVIL_ENCHANT_BASE_XP` | `int` | `12` |
| `ANVIL_ENCHANT_XP_PER_LEVEL_COST` | `int` | `3` |
| `ANVIL_BOOK_BONUS_XP` | `int` | `15` |
| `ANVIL_COMBINE_BONUS_XP` | `int` | `10` |
| `ANVIL_MAX_XP` | `int` | `180` |

## Persistent data keys

| PDC key |
| --- |
| `rune_type` |
| `healing_rune` |
| `greater_healing_rune` |
| `flame_rune` |
| `greater_fire_rune` |
| `lightning_rune` |
| `greater_lightning_rune` |
| `ice_rune` |
| `greater_ice_rune` |
| `rune_xp` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `registerRecipes()` | `void` | private |
| `createRuneStatic(Main plugin, String type)` | `ItemStack` | public |
| `registerHealingRune()` | `void` | private |
| `registerGreaterHealingRune()` | `void` | private |
| `registerFlameRune()` | `void` | private |
| `registerGreaterFireRune()` | `void` | private |
| `registerLightningRune()` | `void` | private |
| `registerGreaterLightningRune()` | `void` | private |
| `registerIceRune()` | `void` | private |
| `registerGreaterIceRune()` | `void` | private |
| `createRune(String type, String name, String description, int craftXP)` | `ItemStack` | private |
| `onRuneCraft(CraftItemEvent event)` | `void` | public |
| `sendCastBar(Player player, String message)` | `void` | private |
| `onRuneUse(PlayerInteractEvent event)` | `void` | public |
| `applyEarlySorceryPerks(Player player, String runeType, int manaCost)` | `void` | private |
| `tryAddMana(Player player, int amount)` | `void` | private |
| `getScaledRuneDamage(Player player, String runeType, double baseDamage)` | `double` | private |
| `getSpellCost(String runeType)` | `int` | public |
| `getSpellCastXP(String spellId)` | `int` | public |
| `awardSpellCastXP(Player player, String spellId)` | `void` | public |
| `useHealingRune(Player player, ItemStack item, double healAmount)` | `boolean` | private |
| `useFireRune(Player player, ItemStack item, double damage, int fireTicks)` | `boolean` | private |
| `useLightningRune(Player player, ItemStack item, int radius, double damage)` | `boolean` | private |
| `useIceRune(Player player, ItemStack item, int radius, double damage, int slowSeconds, int slowAmplifier)` | `boolean` | private |
| `isValidRuneTarget(Player caster, Entity entity)` | `boolean` | private |
| `getRuneType(ItemStack item)` | `String` | private |
| `getRuneCraftXP(ItemStack item)` | `int` | private |
| `consumeRune(Player player, ItemStack item)` | `void` | private |
| `isBasicRune(String runeType)` | `boolean` | private |
| `consumeOne(Player player, ItemStack item)` | `void` | private |
| `onEnchantingTable(EnchantItemEvent event)` | `void` | public |
| `onAnvilEnchantTake(InventoryClickEvent event)` | `void` | public |
| `applySorceryXPBoost(Player player, int xp)` | `int` | private |
| `isAnvilEnchantingAction(ItemStack left, ItemStack right, ItemStack result)` | `boolean` | private |
| `hasEnchantments(ItemStack item)` | `boolean` | private |
| `countEnchantments(ItemStack item)` | `int` | private |
| `getAllEnchantments(ItemStack item)` | `Map<Enchantment, Integer>` | private |
| `getEnchantItemBonus(Material material)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ManaSystem.ManaManager` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
