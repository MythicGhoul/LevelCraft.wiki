# Ranger Path

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml / RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal ID:** `Ranger` · **Shown name:** Ranger · **GUI slot:** 14 · **Icon:** `BOW`

## Class design

- A hunter of wild lands and hidden trails.
- Rangers thrive beyond the safety of towns.
- 
- Primary Skill: Hunting
- Secondary Skill: Woodcutting
- 
- Bonuses:
- • Increased projectile damage
- • Better animal drops
- • Future tracking perks

## Primary and secondary skills

| Attribute | Value |
| --- | --- |
| Primary | HUNTING |
| Secondary | WOODCUTTING |
| Passive set | RANGER |
| Enabled | Yes |

## All title milestones (by Total Level)

| Required Total Level | Title |
| --- | --- |
| 0 | Tracker |
| 50 | Pathfinder |
| 100 | Hunter |
| 200 | Beast Slayer |
| 300 | Wildstalker |
| 400 | Apex Predator |
| 500 | Nature's Wrath |

## Exact configured passives

| Passive key | Default value |
| --- | --- |
| Projectile-Damage-Per-Tier | 0.06 |
| Animal-Drop-Chance-Per-Tier | 8.0 |
| Max-Bonus-Drop-Amount | 2 |

## How passives scale

Passive strengths are multiplied by the player's **Power Tier**, which is derived from Total Level. See [Power Tiers](Path-Power-Tiers). Some chance rolls are percentages; others are probabilities per movement/travel event as implemented in `RankPassiveBonusListener`.

[All paths](Paths-Overview) · [Power tier table](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
