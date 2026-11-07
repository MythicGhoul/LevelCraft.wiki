# Progression, XP and Total Level

*[Skills](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ExpSystem/SkillXPManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Level and experience rules

- **Each of 11 skills:** begins at 1, cap 50.
- **Required next-level XP:** `round(50 × current_level^1.5)`, with the ordinary Java floating-point rounding behavior.
- **Total Level:** compute `raw_sum = sum(clamp(skill_level, 1, 50))` and `progress = clamp((raw_sum − 11) ÷ (11 × 49), 0, 1)`, then `1 + round(progress × 549)`. That makes all skills at 1 yield Total Level 1 and all at 50 yield 550.
- **Spawn restriction:** direct Mining, Woodcutting, Farming and Excavation XP is blocked in the horizontal **125-block radius** around each world's spawn point. Party-shared XP is exempt from the receiver-side spawn check.
- **XP multiplier order:** socket XP bonus (main/offhand) → Prestige XP bonus → racial XP bonus → global XP event multiplier → party sharing and tamed-wolf XP sharing. Shares are not multiplied again.
- At level 50, normal personal XP stops, while party/wolf sharing can still run.

## Next-level XP examples

| Current skill level | XP needed to next level |
| --- | --- |
| 1 | 50 |
| 2 | 141 |
| 5 | 559 |
| 10 | 1581 |
| 15 | 2905 |
| 20 | 4472 |
| 25 | 6250 |
| 30 | 8216 |
| 40 | 12649 |
| 49 | 17150 |

## Skill cap and prestige

Prestige is a separate progression loop configured in `config.yml` under `Prestige`. It may reset selected skills and grant Ascension bonuses; see [Prestige and Ascension](Prestige-and-Ascension).

## Additional progression interactions

The 11 skill systems track a combination of combat, resource gathering, crafting, spells, fishing, environment exploration, and other event listeners. Each skill page identifies its qualifying events, random perk chances and exact config values.

---

[← Wiki home](Home) · [All pages](All-Pages)
