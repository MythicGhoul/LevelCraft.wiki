# Scholar Path

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml / RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal ID:** `Scholar` · **Shown name:** Scholar · **GUI slot:** 16 · **Icon:** `ENCHANTED_BOOK`

## Class design

- A seeker of knowledge and ancient power.
- Scholars master magic, XP, and discovery.
- 
- Primary Skill: Sorcery
- Secondary Skill: Exploration
- 
- Bonuses:
- • Bonus vanilla XP from kills
- • Future mana cost reduction
- • Future magical loot bonuses

## Primary and secondary skills

| Attribute | Value |
| --- | --- |
| Primary | SORCERY |
| Secondary | EXPLORATION |
| Passive set | SCHOLAR |
| Enabled | Yes |

## All title milestones (by Total Level)

| Required Total Level | Title |
| --- | --- |
| 0 | Novice |
| 50 | Researcher |
| 100 | Scribe |
| 200 | High Scholar |
| 300 | Lorekeeper |
| 400 | Arch Sage |
| 500 | Grand Oracle |

## Exact configured passives

| Passive key | Default value |
| --- | --- |
| Vanilla-XP-Bonus-Per-Tier | 0.1 |
| XP-Message-Chance | 10.0 |

## How passives scale

Passive strengths are multiplied by the player's **Power Tier**, which is derived from Total Level. See [Power Tiers](Path-Power-Tiers). Some chance rolls are percentages; others are probabilities per movement/travel event as implemented in `RankPassiveBonusListener`.

[All paths](Paths-Overview) · [Power tier table](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
