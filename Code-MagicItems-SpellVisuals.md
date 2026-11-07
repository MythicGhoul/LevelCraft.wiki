# SpellVisuals — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/SpellVisuals.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/SpellVisuals.java` · **Package:** `MagicItems` · **Lines:** 1736.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onMeteorHit` | `ProjectileHitEvent` |
| `onMeteorExplode` | `EntityExplodeEvent` |
| `onMeteorFire` | `EntityCombustByEntityEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `METEOR_NAME` | `String` | `"LEVELCRAFT_METEOR"` |
| `METEOR_DAMAGE` | `Map<UUID, Double>` | `new ConcurrentHashMap<>()` |
| `POISON` | `Color` | `Color.fromRGB(90, 230, 70)` |
| `EARTH` | `Color` | `Color.fromRGB(145, 92, 48)` |
| `WIND` | `Color` | `Color.fromRGB(205, 245, 255)` |
| `BLOOD` | `Color` | `Color.fromRGB(160, 20, 45)` |
| `VOID` | `Color` | `Color.fromRGB(100, 35, 175)` |
| `ARCANE` | `Color` | `Color.fromRGB(205, 75, 255)` |
| `NATURE` | `Color` | `Color.fromRGB(65, 190, 85)` |
| `NECROTIC` | `Color` | `Color.fromRGB(65, 65, 80)` |
| `LIGHT` | `Color` | `Color.fromRGB(255, 235, 125)` |
| `COSMIC` | `Color` | `Color.fromRGB(105, 175, 255)` |
| `NULL` | `Color` | `Color.fromRGB(35, 8, 55)` |
| `DOOM_RED` | `Color` | `Color.fromRGB(235, 24, 32)` |
| `DOOM_HOT` | `Color` | `Color.fromRGB(255, 115, 55)` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `castFlameStream(Player player, int range, double damage)` | `void` | public |
| `castIceStream(Player player, int range, double damage)` | `void` | public |
| `castLightningStream(Player player, int range, double damage)` | `void` | public |
| `castVenomBolt(Player player, double damage)` | `void` | public |
| `castToxicCloud(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castStoneShard(Player player, double damage)` | `void` | public |
| `castEarthquake(Player player, double damage)` | `void` | public |
| `castWindSlash(Player player, double damage)` | `void` | public |
| `castCyclone(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castLifeDrain(Player player, double damage)` | `boolean` | public |
| `castSoulSiphon(Player player, double damage)` | `boolean` | public |
| `castVoidBolt(Player player, double damage)` | `void` | public |
| `castVoidRift(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castArcaneMissile(Player player, double damage)` | `void` | public |
| `castArcaneBarrage(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castThornLash(Player player, double damage)` | `void` | public |
| `castOvergrowth(Player player, double damage)` | `void` | public |
| `castWitherTouch(Player player, double damage)` | `void` | public |
| `castDeathWave(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castRadiantBolt(Player player, double damage)` | `void` | public |
| `castSanctuary(Player player, double healPerPulse)` | `void` | public |
| `run()` | `void` | public |
| `castManaShield(Player player, double shieldAmount)` | `void` | public |
| `castBlink(Player player)` | `boolean` | public |
| `castPhaseStep(Player player)` | `boolean` | public |
| `castChainLightning(Player player, double damage)` | `void` | public |
| `castFrostNova(Player player, double damage)` | `void` | public |
| `castFlameNova(Player player, double damage)` | `void` | public |
| `castApocalypse(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castAbsoluteZero(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castWrathOfTheStorm(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castWorldbreaker(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castEyeOfTheAbyss(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castReapersHarvest(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castBloodMoon(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castHeavensJudgement(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castNaturesWrath(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castTempest(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castArcaneAnnihilation(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castEventHorizon(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castCelestialRuin(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castChronostasis(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castNullDominion(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `castDoom(Player player, double damage)` | `void` | public |
| `run()` | `void` | public |
| `startDoomSingularity(Player player, Location core, double damage)` | `void` | private |
| `run()` | `void` | public |
| `drawDoomEclipse(Location center, double radius, double rotation)` | `void` | private |
| `strikeMeteorImpact(Player player, Location impact, double damage, double radius, boolean ignite)` | `void` | private |
| `stormStrike(Player player, Location location, double damage, double radius)` | `void` | private |
| `getGroundMaterial(Location center)` | `Material` | private |
| `castMeteor(Player player, double damage)` | `void` | public |
| `onMeteorHit(ProjectileHitEvent event)` | `void` | public |
| `onMeteorExplode(EntityExplodeEvent event)` | `void` | public |
| `onMeteorFire(EntityCombustByEntityEvent event)` | `void` | public |
| `isMeteor(Fireball fireball)` | `boolean` | private |
| `drawAndFindTarget(Player player, int range, Particle particle, double raySize)` | `LivingEntity` | private |
| `drawColoredBeam(Player player, double range, Color color, float size, double raySize)` | `LivingEntity` | private |
| `drawCustomBeam(Player player, Location start, Vector direction, double range, Color color, float size, double raySize)` | `LivingEntity` | private |
| `findTarget(Player player, double range, double raySize)` | `LivingEntity` | private |
| `getTargetLocation(Player player, double range)` | `Location` | private |
| `nearbyLiving(Location center, double radius, Player caster)` | `List<LivingEntity>` | private |
| `nearestLiving(Location center, double radius, Player caster, Set<UUID> excluded)` | `LivingEntity` | private |
| `drawLine(Location from, Location to, Color color, float size, double step)` | `void` | private |
| `drawLightningLine(Location from, Location to)` | `void` | private |
| `drawRing(Location center, double radius, Color color, float size, int points)` | `void` | private |
| `drawVerticalRing(Location center, double radius, Color color, float size, int points, boolean xPlane)` | `void` | private |
| `drawParticleRing(Location center, double radius, Particle particle, int points)` | `void` | private |
| `drawBlockRing(Location center, double radius, Material material, int points)` | `void` | private |
| `spawnDust(World world, Location location, Color color, float size, int count, double spread)` | `void` | private |
| `heal(Player player, double amount)` | `void` | private |
| `teleportForward(Player player, double range, Color trailColor)` | `boolean` | private |
| `isUndead(LivingEntity entity)` | `boolean` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
