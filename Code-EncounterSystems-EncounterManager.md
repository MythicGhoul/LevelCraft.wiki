# EncounterManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterManager.java` · **Package:** `EncounterSystems` · **Lines:** 691.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `mob_level` |

## Configuration paths read directly

| Path |
| --- |
| `World-Encounters.Encounters` |
| `World-Encounters.Per-Player-Cooldown-Seconds` |
| `World-Encounters.Max-Active-Global` |
| `World-Encounters.Max-Active-Near-Player` |
| `World-Encounters.Nearby-Encounter-Radius` |
| `World-Encounters.Max-Encounter-Mobs-Near-Player` |
| `World-Encounters.Min-Spawn-Distance` |
| `World-Encounters.Max-Spawn-Distance` |
| `World-Encounters.Spawn-Attempts` |
| `World-Encounters.Disabled-Worlds` |
| `World-Encounters.Spawn-Protection-Radius` |
| `World-Encounters.Avoid-Clan-Claims` |
| `World-Encounters.Minimum-Encounter-Separation` |
| `World-Encounters.Shared-Aggro-Radius` |
| `World-Encounters.Reward-Radius` |
| `World-Encounters.Announce-Spawns` |
| `World-Encounters.Announcement-Radius` |
| `World-Encounters.Announce-Completions` |
| `World-Encounters.Max-Lifetime-Seconds` |
| `World-Encounters.Despawn-Distance` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `reload()` | `void` | public |
| `shutdown()` | `void` | public |
| `reloadTemplates()` | `void` | private |
| `getActiveEncounters()` | `Collection<EncounterInstance>` | public |
| `getEncounterIds()` | `List<String>` | public |
| `getTemplate(String id)` | `EncounterTemplate` | public |
| `getMobFactory()` | `EncounterMobFactory` | public |
| `getActiveCount()` | `int` | public |
| `trySpawnRandomEncounter(Player player)` | `boolean` | public |
| `spawnManual(String id, Player player)` | `EncounterInstance` | public |
| `spawnEncounter(EncounterTemplate template, Location center, Player owner)` | `EncounterInstance` | private |
| `canSpawnFor(Player player)` | `boolean` | private |
| `chooseTemplate(Location reference)` | `EncounterTemplate` | private |
| `chooseTemplateIgnoringLocation()` | `EncounterTemplate` | private |
| `weightedPick(List<EncounterTemplate> templates, int totalWeight)` | `EncounterTemplate` | private |
| `findSpawnLocation(Player player, EncounterTemplate template)` | `Location` | private |
| `passesGlobalLocationProtection(Location location)` | `boolean` | private |
| `isTooCloseToEncounter(Location location)` | `boolean` | private |
| `findPackPosition(Location center, double radius, EncounterTemplate template)` | `Location` | private |
| `isSafeSpawnLocation(Location loc)` | `boolean` | private |
| `indexMember(UUID entityId, UUID encounterId)` | `void` | public |
| `isEncounterMob(LivingEntity entity)` | `boolean` | public |
| `isEncounterLeader(LivingEntity entity)` | `boolean` | public |
| `isSunlightImmune(LivingEntity entity)` | `boolean` | public |
| `addParticipant(LivingEntity encounterMob, Player player)` | `void` | public |
| `aggroPack(LivingEntity source, Player target)` | `void` | public |
| `handleMemberDeath(LivingEntity entity, Player killer)` | `void` | public |
| `getInstance(LivingEntity entity)` | `EncounterInstance` | private |
| `completeEncounter(EncounterInstance instance, Player killer)` | `void` | private |
| `rewardPlayer(Player player, EncounterTemplate template)` | `void` | private |
| `announceSpawn(EncounterInstance instance, EncounterTemplate template, Player owner)` | `void` | private |
| `announceCompletion(EncounterInstance instance, EncounterTemplate template, int rewarded)` | `void` | private |
| `updateLeaderName(LivingEntity entity)` | `void` | public |
| `startCleanupTask()` | `void` | private |
| `cleanup()` | `void` | private |
| `reconcileMembers(EncounterInstance instance)` | `void` | private |
| `hasPlayerNearby(EncounterInstance instance, double maxDistanceSquared)` | `boolean` | private |
| `removeEncounter(EncounterInstance instance, boolean removeEntities)` | `void` | private |
| `clearAll(boolean removeEntities)` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `Utils.MobHealth` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
