# RankPassiveBonusListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/RankManagement/RankPassiveBonusListener.java` · **Package:** `RankManagement` · **Lines:** 625.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onDamage` | `EntityDamageByEntityEvent` |
| `onTakeDamage` | `EntityDamageEvent` |
| `onThiefEvade` | `EntityDamageByEntityEvent` |
| `onAnimalKill` | `EntityDeathEvent` |
| `onThiefPlunder` | `EntityDeathEvent` |
| `onCraft` | `CraftItemEvent` |
| `onFurnaceExtract` | `FurnaceExtractEvent` |
| `onScholarKillXp` | `EntityDeathEvent` |
| `onFoodLoss` | `FoodLevelChangeEvent` |
| `onMove` | `PlayerMoveEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Ranks.` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `applyWarriorDamage(EntityDamageByEntityEvent event, Player player, String rankPath)` | `void` | private |
| `applyRangerProjectileDamage(EntityDamageByEntityEvent event, Player player, String rankPath)` | `void` | private |
| `applyThiefSneakAttack(EntityDamageByEntityEvent event, Player player, String rankPath)` | `void` | private |
| `onTakeDamage(EntityDamageEvent event)` | `void` | public |
| `onThiefEvade(EntityDamageByEntityEvent event)` | `void` | public |
| `onAnimalKill(EntityDeathEvent event)` | `void` | public |
| `onThiefPlunder(EntityDeathEvent event)` | `void` | public |
| `isPlayerCausedDamage(EntityDamageByEntityEvent event)` | `boolean` | private |
| `getFirstPlunderableDrop(List<ItemStack> drops)` | `ItemStack` | private |
| `isPlunderableMaterial(Material material)` | `boolean` | private |
| `getFirstValidDrop(List<ItemStack> drops)` | `ItemStack` | private |
| `onCraft(CraftItemEvent event)` | `void` | public |
| `onFurnaceExtract(FurnaceExtractEvent event)` | `void` | public |
| `onScholarKillXp(EntityDeathEvent event)` | `void` | public |
| `onFoodLoss(FoodLevelChangeEvent event)` | `void` | public |
| `onMove(PlayerMoveEvent event)` | `void` | public |
| `hasChangedBlock(PlayerMoveEvent event)` | `boolean` | private |
| `getAttackingPlayer(EntityDamageByEntityEvent event)` | `Player` | private |
| `chance(double percent)` | `boolean` | private |
| `heal(Player player, double amount)` | `void` | private |
| `getNomadReward(String rankPath)` | `Material` | private |
| `pretty(Material material)` | `String` | private |
| `getDouble(String rankPath, String setting, double fallback)` | `double` | private |
| `getInt(String rankPath, String setting, int fallback)` | `int` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
