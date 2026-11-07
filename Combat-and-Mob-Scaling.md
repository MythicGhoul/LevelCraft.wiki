# Combat, Mob Levels and Difficulty

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `MobScaling.java / config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Normal mob level targeting

The spawning code (`MobScaling.getMobLevel`) considers **Survival and Adventure players within 128 blocks** of the spawn location, uses the **lowest nearby Total Level** (normalized 1–550), and applies a triangular random spread around that level. Players in Creative/Spectator and dead players do not contribute. With no eligible player, mobs default to level 1. After the mob is tagged with `mob_level`, its level does not change when a stronger player walks nearby.

The current config sets `Mob-Scaling.Spawn-Range.Min-Factor` and `Max-Factor` and introduces gentler curves before the challenge breakpoint. The old `Distance-Lvl-Up` key is retained for compatibility but does not drive ordinary player-based mob levels.

## Stat progression and caps

| Configuration key | Current default |
| --- | --- |
| Max-Lvl | 550 |
| Distance-Lvl-Up | 250 |
| Enabled | Yes |
| Spawn-Range.Min-Factor | 0.9 |
| Spawn-Range.Max-Factor | 1.1 |
| Progression.Enabled | Yes |
| Progression.Challenge-Starts-At | 150 |
| Progression.Health.Early-Per-Level | 0.015 |
| Progression.Health.Late-Quadratic | 9.5e-05 |
| Progression.Health.Max-Multiplier | 25.0 |
| Progression.Damage.Early-Per-Level | 0.006 |
| Progression.Damage.Late-Quadratic | 3e-05 |
| Progression.Damage.Max-Multiplier | 10.0 |
| Progression.Armor.Early-Per-Level | 0.016 |
| Progression.Armor.Late-Per-Level | 0.022 |
| Progression.Armor.Max-Bonus | 18.0 |
| Progression.Armor-Toughness.Early-Per-Level | 0.005 |
| Progression.Armor-Toughness.Late-Per-Level | 0.02 |
| Progression.Armor-Toughness.Max-Bonus | 10.0 |
| Progression.Knockback-Resistance.Early-Per-Level | 0.0003 |
| Progression.Knockback-Resistance.Late-Per-Level | 0.0011 |
| Progression.Knockback-Resistance.Max-Bonus | 0.55 |
| BloodEffects.Mobs | Yes |
| BloodEffects.Player | Yes |

The virtual-health system allows values above the Bukkit physical health cap while maintaining a real entity max health capped at **1024**. Configured bosses, forced elite bosses, Corruption Guardians, Withers, Wardens and Ender Dragons can use separate level/stat treatment.

## Player damage and gear

Combat skill level, rarity bonus, held item's Power Level, path/race passives, weapon damage, PvP settings, defense and special effects can change final outcomes. Compare [Combat perks](Skill-Combat), [Power Level](Item-Power-Level) and [rarity](Equipment-Rarities).

**Relevant files:** `Utils/MobScaling.java`, `Utils/CombatUtil.java`, `Utils/UniversalVirtualHealthManager.java`, `PlayerSkills/Combat.java`, `Utils/MobHealth.java`.

---

[← Wiki home](Home) · [All pages](All-Pages)
