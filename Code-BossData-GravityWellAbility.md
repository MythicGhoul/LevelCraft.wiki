# GravityWellAbility — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossData/GravityWellAbility.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossData/GravityWellAbility.java` · **Package:** `BossData` · **Lines:** 114.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `execute(LivingEntity boss, Player target)` | `void` | public |
| `run()` | `void` | public |
| `collapse(LivingEntity boss, Location center, double radius, double damage, double pullStrength)` | `void` | private |
| `spawnRing(Location center, double radius, int elapsed)` | `void` | private |
| `isUsableBoss(LivingEntity boss)` | `boolean` | private |
| `isValidTarget(Player player)` | `boolean` | private |
| `isFinite(Vector vector)` | `boolean` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
