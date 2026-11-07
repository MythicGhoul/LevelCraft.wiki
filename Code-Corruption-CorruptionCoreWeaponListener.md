# CorruptionCoreWeaponListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionCoreWeaponListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionCoreWeaponListener.java` · **Package:** `Corruption` · **Lines:** 509.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onShootBow` | `EntityShootBowEvent` |
| `onProjectileLaunch` | `ProjectileLaunchEvent` |
| `onVoidforgedDamage` | `EntityDamageByEntityEvent` |

## Persistent data keys

| PDC key |
| --- |
| `corruption_core_weapon` |
| `corruption_core_level` |
| `corrupted_mob` |
| `corruption_guardian` |
| `corruption_id` |
| `boss_id` |
| `levelcraft_boss` |
| `boss_mob` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Core-Weapons.Enabled` |
| `Corruption.Core-Weapons.Passives.Voidrend-Wither-Chance` |
| `Corruption.Core-Weapons.Passives.Blightreaper-Poison-Chance` |
| `Corruption.Core-Weapons.Passives.Blightreaper-Radius` |
| `Corruption.Core-Weapons.Passives.Soulpiercer-Mark-Chance` |
| `Corruption.Core-Weapons.Passives.Voidscatter-Burst-Chance` |
| `Corruption.Core-Weapons.Passives.Voidscatter-Burst-Damage` |
| `Corruption.Core-Weapons.Passives.Voidscatter-Radius` |
| `Corruption.Core-Weapons.Passives.Riftbreaker-Shockwave-Chance` |
| `Corruption.Core-Weapons.Passives.Riftbreaker-Shockwave-Damage` |
| `Corruption.Core-Weapons.Passives.Riftbreaker-Radius` |
| `Corruption.Core-Weapons.Passives.Abyssal-Pierce-Chance` |
| `Corruption.Core-Weapons.Passives.Abyssal-Pierce-Damage` |
| `Corruption.Core-Weapons.Hit-Effects` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onShootBow(EntityShootBowEvent event)` | `void` | public |
| `onProjectileLaunch(ProjectileLaunchEvent event)` | `void` | public |
| `onVoidforgedDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `applyBonusDamage(EntityDamageByEntityEvent event, int coreLevel)` | `void` | private |
| `applyWeaponPassive(Player attacker, LivingEntity target, String weaponId, int coreLevel)` | `void` | private |
| `applyVoidrend(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `applyBlightreaper(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `applySoulpiercer(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `applyVoidscatter(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `applyRiftbreaker(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `applyAbyssalTrident(Player attacker, LivingEntity target, int coreLevel)` | `void` | private |
| `isCoreWeapon(ItemStack item)` | `boolean` | private |
| `getWeaponId(ItemStack item)` | `String` | private |
| `getCoreLevel(ItemStack item)` | `int` | private |
| `isCorruptedEnemy(LivingEntity entity)` | `boolean` | private |
| `clampCoreLevel(int coreLevel)` | `int` | private |
| `roll(double chance)` | `boolean` | private |
| `playHitEffects(LivingEntity target, String weaponId)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
