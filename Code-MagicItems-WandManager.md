# WandManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/WandManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/WandManager.java` · **Package:** `MagicItems` · **Lines:** 553.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onPrepareWandCraft` | `PrepareItemCraftEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MIN_WAND_APPEARANCE` | `int` | `1` |
| `MAX_WAND_APPEARANCE` | `int` | `50` |

## Persistent data keys

| PDC key |
| --- |
| `wand_type` |
| `spell_id` |
| `wand_appearance` |
| `crafted_by` |
| `crafted_by_uuid` |

## Configuration paths read directly

| Path |
| --- |
| `Resource-Pack.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `createWand()` | `ItemStack` | public |
| `createWand(String initialSpellId)` | `ItemStack` | public |
| `ensureUniversalWand(ItemStack wand)` | `void` | public |
| `selectNextSpell(Player player, ItemStack wand)` | `SpellData` | public |
| `selectPreviousSpell(Player player, ItemStack wand)` | `SpellData` | public |
| `cycleLoadoutSpell(Player player, ItemStack wand, int direction)` | `SpellData` | private |
| `ensureSelectedSpellInLoadout(Player player, ItemStack wand)` | `SpellData` | public |
| `setSelectedSpell(ItemStack wand, String spellId)` | `boolean` | public |
| `rerollAppearance(ItemStack wand)` | `void` | public |
| `applyCrafter(ItemStack item, Player player)` | `ItemStack` | public |
| `applyUniversalPresentation(ItemMeta meta, SpellData spell, String craftedBy)` | `void` | private |
| `isHealingSpell(String id)` | `boolean` | private |
| `isUtilitySpell(String id)` | `boolean` | private |
| `getSchoolDisplay(String id)` | `String` | private |
| `applyWandFlags(ItemMeta meta)` | `void` | private |
| `applyAppearance(ItemMeta meta, int appearance)` | `void` | private |
| `randomAppearance()` | `int` | private |
| `findCrafterFromLore(ItemMeta meta)` | `String` | private |
| `isWand(ItemStack item)` | `boolean` | public |
| `onPrepareWandCraft(PrepareItemCraftEvent event)` | `void` | public |
| `containsExistingWand(ItemStack[] matrix)` | `boolean` | private |
| `getDiscoveryManager()` | `SpellDiscoveryManager` | public |
| `getSpellbookGUI()` | `SpellbookGUI` | public |
| `isLegacyWand(ItemStack item)` | `boolean` | public |
| `getSpellCastXP(ItemStack item)` | `int` | public |
| `awardSorceryCastXP(Player player, ItemStack item)` | `void` | public |
| `getSpellId(ItemStack item)` | `String` | public |
| `getAppearance(ItemStack item)` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PlayerSkills.Sorcery` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
