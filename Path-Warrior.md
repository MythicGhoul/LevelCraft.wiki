# Warrior Path

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml / RankPassiveBonusListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal ID:** `Warrior` · **Shown name:** Warrior · **GUI slot:** 10 · **Icon:** `DIAMOND_SWORD`

## Class design

- Forged through battle and bloodshed.
- Warriors grow stronger through combat.
- 
- Primary Skill: Combat
- Secondary Skill: Smithing
- 
- Bonuses:
- • Increased melee damage
- • Reduced incoming damage
- • Small lifesteal chance

## Primary and secondary skills

| Attribute | Value |
| --- | --- |
| Primary | COMBAT |
| Secondary | SMITHING |
| Passive set | WARRIOR |
| Enabled | Yes |

## All title milestones (by Total Level)

| Required Total Level | Title |
| --- | --- |
| 0 | Recruit |
| 50 | Fighter |
| 100 | Gladiator |
| 200 | Warlord |
| 300 | Champion |
| 400 | Conqueror |
| 500 | Mythic Vanguard |

## Exact configured passives

| Passive key | Default value |
| --- | --- |
| Melee-Damage-Per-Tier | 0.05 |
| Lifesteal-Chance-Per-Tier | 3.0 |
| Lifesteal-Base-Amount | 1.0 |
| Lifesteal-Amount-Per-Tier | 1.0 |
| Damage-Reduction-Per-Tier | 0.03 |
| Max-Damage-Reduction | 0.2 |

## How passives scale

Passive strengths are multiplied by the player's **Power Tier**, which is derived from Total Level. See [Power Tiers](Path-Power-Tiers). Some chance rolls are percentages; others are probabilities per movement/travel event as implemented in `RankPassiveBonusListener`.

[All paths](Paths-Overview) · [Power tier table](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
