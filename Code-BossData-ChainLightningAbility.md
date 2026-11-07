# ChainLightningAbility — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossData/ChainLightningAbility.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossData/ChainLightningAbility.java` · **Package:** `BossData` · **Lines:** 118.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `execute(LivingEntity boss, Player target)` | `void` | public |
| `strikeNext(LivingEntity boss, Player target, Location from, double damage, int maxTargets, double jumpRange, int jumpDelay, Set<UUID> struck, int strikes)` | `void` | private |
| `run()` | `void` | public |
| `findNearestUnstruck(Player origin, Set<UUID> struck, double range)` | `Player` | private |
| `drawLightning(Location from, Location to)` | `void` | private |
| `isUsableBoss(LivingEntity boss)` | `boolean` | private |
| `isUsableTarget(Player player)` | `boolean` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
