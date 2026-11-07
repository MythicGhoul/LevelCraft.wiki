# Skill Levels, Total Level, Prestige, XP and Unlock Overview

*[Progression](Home) · [All articles](All-Pages)*

> **Source of truth:** `SkillXPManager.java / MilestoneManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Skill progression

- **11 skills**, with individual levels **1–50**.
- Individual skill XP requirement is derived from the current `SkillXPManager` curve; check the [skill overview](Skills-Overview) and per-skill article.
- **Total Level is normalized 1–550** based on progression through skills. A completely fresh player with every skill at 1 shows Total Level 1, not 11.
- Perks/abilities activate at skill levels **5, 10, 15, 20, 25, 40 and 50**, but the milestone announcement titles are **10, 25, 40 and 50**.
- Path passives can strengthen as the selected path's **Power Tier** changes; path settings come from `RankConfig.yml`.
- Races provide a set of benefits and at least one tradeoff; these bonuses do not automatically replace skill milestones.
- Prestige is a separate long-term system with perks, points and XP multipliers.

## XP multiplier order and caveats

LevelCraft calculates base skill XP from each event (kill, harvest, mining, crafting, fishing, etc.), then applies eligible perk, race/path, prestige, party and timed event modifiers through the actual event pipeline. Exact rounding and whether a modifier stacks depends on each subsystem's call path. A simplistic promise like “every source doubles during events” is not guaranteed without confirming the corresponding listener calls `XPEventManager`.

[Individual skills](Skills-Overview) · [Prestige](Prestige-and-Ascension) · [Races](Races-Overview) · [Paths](Paths-Overview) · [XP event](XP-Events)

---

[← Wiki home](Home) · [All pages](All-Pages)
