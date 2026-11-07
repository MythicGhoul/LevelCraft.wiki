# Combat — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/PlayerSkills/Combat.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/PlayerSkills/Combat.java` · **Package:** `PlayerSkills` · **Lines:** 838.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onSaturationRegen` | `EntityRegainHealthEvent` |
| `onCombatDamage` | `EntityDamageByEntityEvent` |
| `onKill` | `EntityDeathEvent` |
| `onJoin` | `PlayerJoinEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_LEVEL` | `int` | `50` |
| `MAX_PLAYER_DAMAGE_TO_MOBS` | `double` | `500.0D` |
| `MAX_PLAYER_DAMAGE_TO_PLAYERS` | `double` | `175.0D` |
| `LAST_STAND_COOLDOWN_MS` | `long` | `60000L` |

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |
| `combat_level` |

## Configuration paths read directly

| Path |
| --- |
| `Combat.Unarmed.Treat-Non-Weapons-As-Unarmed` |
| `Combat.Hostile-Mobs.` |
| `Souls.Gain.Fragments.Enabled` |
| `Souls.Gain.Fragments.Drop-Chance` |
| `Combat.Player-Kills.Base-Min` |
| `Combat.Player-Kills.Base-Max` |
| `Combat.Player-Kills.XP-Per-Total-Level` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `createSoulFragmentDrop()` | `ItemStack` | private |
| `onSaturationRegen(EntityRegainHealthEvent event)` | `void` | public |
| `onCombatDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `capPlayerDamage(LivingEntity target, double damage)` | `double` | private |
| `getMobDamageMultiplier(int mobLevel)` | `double` | private |
| `getProjectileWeapon(Player player, Projectile projectile)` | `ItemStack` | private |
| `isProjectileWeapon(ItemStack item)` | `boolean` | private |
| `isProjectileWeapon(Material type)` | `boolean` | private |
| `isUnarmedAttack(ItemStack item)` | `boolean` | private |
| `isCombatItem(Material type)` | `boolean` | private |
| `calculateUnarmedDamage(double vanillaDamage, int combatLevel)` | `double` | private |
| `tryAdrenalineRush(Player player, int combatLevel)` | `void` | private |
| `applyCrushingBlow(Player player, LivingEntity target, int combatLevel)` | `void` | private |
| `tryLastStand(Player player, EntityDamageByEntityEvent event)` | `void` | private |
| `tryBattleMomentum(Player player, int combatLevel)` | `void` | private |
| `sendCombatAction(Player player, String message)` | `void` | private |
| `onKill(EntityDeathEvent event)` | `void` | public |
| `getPlayerKillXP(int killedTotalLevel)` | `int` | private |
| `getCombatXP(Entity entity)` | `int` | private |
| `getMobLevel(Entity entity)` | `int` | private |
| `applyMobLevelExpBonus(int baseXP, int mobLevel)` | `int` | private |
| `getXPFromRange(FileConfiguration cfg, String path)` | `int` | private |
| `applyCombatScaling(Player player, int level)` | `void` | public |
| `getHealthBonus(Player player)` | `double` | public |
| `getDamageBonus(Player player)` | `double` | public |
| `getHealthBonusFromLevel(int level)` | `double` | public |
| `getDamageBonusFromLevel(int level)` | `double` | public |
| `onJoin(PlayerJoinEvent event)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `ItemHandlers.RarityApplier` |
| `Quests.QuestType` |
| `PrestigeSystem.PrestigeManager` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `SoulSystem.SoulType` |
| `SoulSystem.SoulsManager` |
| `Utils.CombatUtil` |
| `Utils.Lang` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
