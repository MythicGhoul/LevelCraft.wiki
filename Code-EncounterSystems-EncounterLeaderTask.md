# EncounterLeaderTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterLeaderTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterLeaderTask.java` · **Package:** `EncounterSystems` · **Lines:** 211.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `stop()` | `void` | public |
| `tick()` | `void` | private |
| `useAbility(EncounterInstance instance, EncounterTemplate template, LivingEntity leader)` | `void` | private |
| `rally(EncounterInstance instance, LivingEntity leader)` | `void` | private |
| `slimeBurst(LivingEntity leader)` | `void` | private |
| `webBurst(LivingEntity leader)` | `void` | private |
| `boneRally(EncounterInstance instance, LivingEntity leader)` | `void` | private |
| `hellfire(LivingEntity leader)` | `void` | private |
| `voidStep(LivingEntity leader)` | `void` | private |
| `hivePulse(EncounterInstance instance, LivingEntity leader)` | `void` | private |
| `forEachLivingMember(EncounterInstance instance, java.util.function.Consumer<LivingEntity> consumer)` | `void` | private |
| `nearbyPlayers(LivingEntity leader, double radius)` | `java.util.List<Player>` | private |
| `nearestPlayer(LivingEntity leader, double radius)` | `Player` | private |
| `getBurstDamage(LivingEntity leader, double fraction, double cap)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Corruption.CorruptionHiveManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
