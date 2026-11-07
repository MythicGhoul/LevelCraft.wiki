# EncounterListener — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterListener.java` · **Package:** `EncounterSystems` · **Lines:** 123.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onEncounterMobDamaged` | `EntityDamageByEntityEvent` |
| `onEncounterMobTargetsPlayer` | `EntityTargetLivingEntityEvent` |
| `onEncounterMobHurtsPlayer` | `EntityDamageByEntityEvent` |
| `onEncounterMobDeath` | `EntityDeathEvent` |
| `onEncounterSlimeSplit` | `SlimeSplitEvent` |
| `onEncounterSunlightBurn` | `EntityCombustEvent` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onEncounterMobDamaged(EntityDamageByEntityEvent event)` | `void` | public |
| `onEncounterMobTargetsPlayer(EntityTargetLivingEntityEvent event)` | `void` | public |
| `onEncounterMobHurtsPlayer(EntityDamageByEntityEvent event)` | `void` | public |
| `onEncounterMobDeath(EntityDeathEvent event)` | `void` | public |
| `onEncounterSlimeSplit(SlimeSplitEvent event)` | `void` | public |
| `onEncounterSunlightBurn(EntityCombustEvent event)` | `void` | public |
| `getPlayerAttacker(Entity entity)` | `Player` | private |
| `getLivingAttacker(Entity entity)` | `LivingEntity` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
