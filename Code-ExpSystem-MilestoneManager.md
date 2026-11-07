# MilestoneManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/MilestoneManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ExpSystem/MilestoneManager.java` · **Package:** `ExpSystem` · **Lines:** 175.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `checkMilestones(Player player, SkillType skill, int level)` | `void` | public |
| `checkMilestone(Player player, SkillType skill, int level, int milestone)` | `void` | private |
| `sendDiscordMilestone(Player player, SkillType skill, int milestone, String milestoneName)` | `void` | private |
| `getMilestoneName(SkillType skill, int milestone)` | `String` | private |
| `hasMilestone(Player player, SkillType skill, int milestone)` | `boolean` | public |
| `syncMilestones(Player player, SkillType skill, int level)` | `void` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
