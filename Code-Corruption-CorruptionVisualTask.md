# CorruptionVisualTask — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Corruption/CorruptionVisualTask.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Corruption/CorruptionVisualTask.java` · **Package:** `Corruption` · **Lines:** 274.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `CORE_BLINDNESS_BASE_RADIUS` | `int` | `16` |
| `CORE_BLINDNESS_RADIUS_PER_LEVEL` | `int` | `2` |
| `CORE_BLINDNESS_MAX_RADIUS` | `int` | `36` |
| `CORE_BLINDNESS_DURATION_TICKS` | `int` | `80` |
| `CORE_BLINDNESS_AMPLIFIER` | `int` | `0` |
| `CORE_MINING_FATIGUE_DURATION_TICKS` | `int` | `80` |
| `CORE_MINING_FATIGUE_AMPLIFIER` | `int` | `0` |
| `CORE_PARTICLE_VIEW_DISTANCE` | `int` | `72` |

## Configuration paths read directly

| Path |
| --- |
| `Corruption.Visuals.Enabled` |
| `Corruption.Visuals.Particle-Interval-Ticks` |
| `Corruption.Visuals.Core-Particles` |
| `Corruption.Visuals.Ambient-Sounds` |
| `Corruption.Visuals.Player-Ambience` |
| `Corruption.Player-Debuffs.Enabled` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `start()` | `void` | public |
| `getActiveCorruptions()` | `List<CorruptionData>` | private |
| `playCoreVisuals(List<CorruptionData> activeCorruptions)` | `void` | private |
| `hasPlayerNear(Location loc, int radius)` | `boolean` | private |
| `playPlayerAmbience(List<CorruptionData> activeCorruptions)` | `void` | private |
| `isValidVisualPlayer(Player player)` | `boolean` | private |
| `applyOuterDebuffs(Player player)` | `void` | private |
| `applyCoreDebuffs(Player player, List<CorruptionData> activeCorruptions)` | `void` | private |
| `getNearbyCoreHardcoded(Player player, List<CorruptionData> activeCorruptions)` | `CorruptionData` | private |
| `getHardcodedCoreBlindnessRadius(int level)` | `int` | private |
| `applyConfigEffect(Player player, String path, PotionEffectType type)` | `void` | private |
| `getLevelPath(CorruptionData data)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
