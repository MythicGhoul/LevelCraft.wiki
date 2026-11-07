# DeathBeamAbility — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/BossData/DeathBeamAbility.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/BossData/DeathBeamAbility.java` · **Package:** `BossData` · **Lines:** 98.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `execute(LivingEntity boss, Player target)` | `void` | public |
| `run()` | `void` | public |
| `beamEnd(Location from, Location target, double range)` | `Location` | private |
| `fireBeam(LivingEntity boss, Location from, Location end, double width, double damage, int fireTicks)` | `void` | private |
| `distanceToSegment(Location point, Location start, Location end)` | `double` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
