# WandListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/WandListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/WandListener.java` · **Package:** `MagicItems` · **Lines:** 637.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onWandUse` | `PlayerInteractEvent` |

## Persistent data keys

| PDC key |
| --- |
| `wand_cooldown_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onWandUse(PlayerInteractEvent event)` | `void` | public |
| `awardSorcerySpellXP(Player player, SpellData spell)` | `void` | private |
| `handleSpellQuestProgress(Player player, SpellData spell)` | `void` | private |
| `progressSchool(Player player, String spellId, String school, String... matches)` | `void` | private |
| `getOrCreateCooldownKey(ItemStack wand)` | `String` | private |
| `getRemainingCooldownMillis(String cooldownKey, String spellId)` | `long` | private |
| `startCooldown(String cooldownKey, SpellData spell, Player player)` | `void` | private |
| `getEffectiveManaCost(Player player, SpellData spell)` | `int` | private |
| `applyManaPerks(Player player, int manaCost)` | `void` | private |
| `getScaledHealing(Player player, double baseHealing)` | `double` | private |
| `getScaledShield(Player player)` | `double` | private |
| `sendCastBar(Player player, String message)` | `void` | private |
| `castSpell(Player player, SpellData spell)` | `boolean` | private |
| `getMaxHealth(Player player)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ManaSystem.ManaManager` |
| `PlayerSkills.Sorcery` |
| `Quests.QuestType` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
