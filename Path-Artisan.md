# Artisan Path

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml / RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal ID:** `Artisan` · **Shown name:** Artisan · **GUI slot:** 12 · **Icon:** `ANVIL`

## Class design

- A master of craft, forge, and trade.
- Artisans turn materials into power.
- 
- Primary Skill: Smithing
- Secondary Skill: Farming
- 
- Bonuses:
- • Bonus crafting rewards
- • Bonus smelting rewards
- • Future forge cost reduction

## Primary and secondary skills

| Attribute | Value |
| --- | --- |
| Primary | SMITHING |
| Secondary | FARMING |
| Passive set | ARTISAN |
| Enabled | Yes |

## All title milestones (by Total Level)

| Required Total Level | Title |
| --- | --- |
| 0 | Apprentice |
| 50 | Crafter |
| 100 | Smith |
| 200 | Master Artisan |
| 300 | Forge Lord |
| 400 | Relic Shaper |
| 500 | Celestial Forger |

## Exact configured passives

| Passive key | Default value |
| --- | --- |
| Craft-Bonus-Chance-Per-Tier | 4.0 |
| Smelting-Bonus-Chance-Per-Tier | 5.0 |

## How passives scale

Passive strengths are multiplied by the player's **Power Tier**, which is derived from Total Level. See [Power Tiers](Path-Power-Tiers). Some chance rolls are percentages; others are probabilities per movement/travel event as implemented in `RankPassiveBonusListener`.

[All paths](Paths-Overview) · [Power tier table](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
