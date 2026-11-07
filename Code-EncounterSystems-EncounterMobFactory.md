# EncounterMobFactory — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterMobFactory.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterMobFactory.java` · **Package:** `EncounterSystems` · **Lines:** 151.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `encounter_mob` |
| `encounter_id` |
| `encounter_type` |
| `encounter_leader` |
| `encounter_leader_name` |
| `corrupted_mob` |
| `corruption_prefix` |

## Configuration paths read directly

| Path |
| --- |
| `World-Encounters.Spawn-Particles` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `spawnMob(EncounterInstance instance, EncounterTemplate template, EntityType type, Location location, boolean leader)` | `LivingEntity` | public |
| `tagExisting(LivingEntity living, EncounterInstance instance, EncounterTemplate template, boolean leader)` | `void` | public |
| `applyLeaderStats(LivingEntity leader, EncounterTemplate template)` | `void` | private |
| `getEncounterMobKey()` | `NamespacedKey` | public |
| `getEncounterIdKey()` | `NamespacedKey` | public |
| `getEncounterTypeKey()` | `NamespacedKey` | public |
| `getLeaderKey()` | `NamespacedKey` | public |
| `getLeaderNameKey()` | `NamespacedKey` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
