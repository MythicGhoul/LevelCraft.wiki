# ExpCrystalManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/ExpCrystalManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/ExpCrystalManager.java` · **Package:** `ExpSystem` · **Lines:** 174.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `skill_exp_crystal` |

## Configuration paths read directly

| Path |
| --- |
| `settings.enabled` |
| `settings.allow-silk-touch` |
| `settings.allow-creative` |
| `settings.vein-mining-drops` |
| `settings.drop-at-block` |
| `settings.prevent-player-placed-ores` |
| `ores.` |
| `models.` |
| `rewards.min-exp` |
| `rewards.max-exp` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `reload()` | `void` | public |
| `enabled()` | `boolean` | public |
| `allowSilkTouch()` | `boolean` | public |
| `allowCreative()` | `boolean` | public |
| `veinMiningDrops()` | `boolean` | public |
| `dropAtBlock()` | `boolean` | public |
| `preventPlacedOres()` | `boolean` | public |
| `chance(Material ore)` | `double` | public |
| `randomSkill()` | `SkillType` | public |
| `accent(SkillType skill)` | `String` | private |
| `legend(SkillType skill)` | `String[]` | private |
| `create(SkillType skill, int amount)` | `ItemStack` | public |
| `identify(ItemStack item)` | `SkillType` | public |
| `minXP()` | `int` | public |
| `maxXP()` | `int` | public |
| `redeem(Player player, SkillType skill)` | `void` | public |
| `tryDrop(Player player, org.bukkit.block.Block block, Material ore)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
