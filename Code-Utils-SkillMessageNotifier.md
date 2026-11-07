# SkillMessageNotifier — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/SkillMessageNotifier.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/SkillMessageNotifier.java` · **Package:** `Utils` · **Lines:** 78.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MESSAGE_COOLDOWNS` | `Map<UUID, Map<String, Long>>` | `new HashMap<>()` |

## Configuration paths read directly

| Path |
| --- |
| `Skill-Messages.Enabled` |
| `Skill-Messages.Cooldown-Seconds` |
| `Skill-Messages.Action-Bar` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `send(Plugin plugin, Player player, String cooldownKey, String message)` | `void` | public |
| `cleanupOldEntries(long now, long maxAgeMs)` | `void` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
