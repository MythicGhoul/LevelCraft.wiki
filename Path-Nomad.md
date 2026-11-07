# Nomad Path

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml / RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal ID:** `Nomad` · **Shown name:** Nomad · **GUI slot:** 22 · **Icon:** `COMPASS`

## Class design

- A wanderer drawn to treasure and forgotten places.
- Nomads survive through movement and discovery.
- 
- Primary Skill: Exploration
- Secondary Skill: Excavation
- 
- Bonuses:
- • Chance to save hunger loss
- • Rare treasure while travelling
- • Future discovery bonuses

## Primary and secondary skills

| Attribute | Value |
| --- | --- |
| Primary | EXPLORATION |
| Secondary | EXCAVATION |
| Passive set | NOMAD |
| Enabled | Yes |

## All title milestones (by Total Level)

| Required Total Level | Title |
| --- | --- |
| 0 | Rookie |
| 50 | Wanderer |
| 100 | Explorer |
| 200 | Wayfarer |
| 300 | Trailblazer |
| 400 | Realmstrider |
| 500 | Worldwalker |

## Exact configured passives

| Passive key | Default value |
| --- | --- |
| Hunger-Save-Chance-Per-Tier | 10.0 |
| Travel-Treasure-Chance-Per-Tier | 0.015 |
| Travel-Treasure-Rewards | BREAD, TORCH, COAL, RAW_IRON, EMERALD, EXPERIENCE_BOTTLE |

## How passives scale

Passive strengths are multiplied by the player's **Power Tier**, which is derived from Total Level. See [Power Tiers](Path-Power-Tiers). Some chance rolls are percentages; others are probabilities per movement/travel event as implemented in `RankPassiveBonusListener`.

[All paths](Paths-Overview) · [Power tier table](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
