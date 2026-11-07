# SkillToggleManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/SkillToggleManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/SkillToggleManager.java` · **Package:** `ExpSystem` · **Lines:** 72.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `TOGGLEABLE_LEVELS` | `int[]` | `{ 5, 10, 15, 20, 25, 40, 50 }` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `isToggleableLevel(int level)` | `boolean` | public |
| `isUnlocked(Player player, SkillType skill, int requiredLevel)` | `boolean` | public |
| `isEnabled(Player player, SkillType skill, int requiredLevel)` | `boolean` | public |
| `isDisabled(Player player, SkillType skill, int requiredLevel)` | `boolean` | public |
| `toggle(Player player, SkillType skill, int requiredLevel)` | `boolean` | public |
| `setEnabled(Player player, SkillType skill, int requiredLevel, boolean enabled)` | `void` | public |
| `getPath(Player player, SkillType skill, int requiredLevel)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.StatsConfig` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
