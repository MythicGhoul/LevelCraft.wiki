# TransmutationManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationManager.java` · **Package:** `TransmutationSystem` · **Lines:** 327.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MAX_RECONSTRUCTION_BATCH` | `int` | `64` |

## Configuration paths read directly

| Path |
| --- |
| `Player-Stats.` |
| `Souls.Maximum` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getBalance(Player player)` | `long` | public |
| `resolve(ItemStack item)` | `ResolvedTransmutationItem` | public |
| `getBreakdownValue(ItemStack item)` | `long` | public |
| `getCreationCost(ItemStack blueprint)` | `long` | public |
| `getCreationCost(ItemStack blueprint, int amount)` | `long` | public |
| `getMaxReconstructionBatch()` | `int` | public |
| `processAutomatedMatter(UUID owner, Inventory inventory, int maxItems)` | `long` | public |
| `breakdown(Player player, ItemStack stack)` | `boolean` | public |
| `reconstruct(Player player, ItemStack blueprint)` | `ItemStack` | public |
| `reconstructBatch(Player player, ItemStack blueprint, int requestedAmount)` | `int` | public |
| `getSouls(Player player)` | `int` | public |
| `getMaxSouls()` | `int` | public |
| `getSoulSacrificeReward()` | `long` | public |
| `getSoulCreationCost()` | `long` | public |
| `sacrificePlayerSoul(Player player)` | `boolean` | public |
| `reconstructPlayerSoul(Player player)` | `boolean` | public |
| `setSouls(Player player, int souls)` | `void` | private |
| `giveSafely(Player player, ItemStack item)` | `void` | public |
| `format(long value)` | `String` | public |
| `safeMultiply(long a, long b)` | `long` | private |
| `strip(String value)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
