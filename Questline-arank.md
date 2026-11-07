# Rank Exam > A — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `arank`

- Complete the A-Rank combat, magic and corruption examination.
- Requires B-Rank access.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > A |
| Icon | DIAMOND |
| Slot | -1 |
| Sequential | Yes |
| Permission-Tier | B |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Wither You Like It Or Not](Quest-arank-wither-skeletons) | KILL_MOB | WITHER_SKELETON | 250 |
| 2 | [Ender The Line](Quest-arank-endermen) | KILL_MOB | ENDERMAN | 300 |
| 3 | [Brute Force And Ignorance](Quest-arank-brutes) | KILL_MOB | PIGLIN_BRUTE | 150 |
| 4 | [Ravaging Reviews](Quest-arank-ravagers) | KILL_MOB | RAVAGER | 50 |
| 5 | [A Titanic Mistake](Quest-arank-titans) | KILL_BOSS | INFERNAL_TITAN | 3 |
| 6 | [Spell It Out For Me](Quest-arank-spells) | CAST_SPELL | ANY | 750 |
| 7 | [Corruption Has Peaked](Quest-arank-cores) | CORRUPTION_CORE | LEVEL_7 | 5 |
| 8 | [Nether Say Nether Again](Quest-arank-swords) | SMITH_ITEM | NETHERITE_SWORD | 10 |
| 9 | [A Small Guild Donation... Apparently](Quest-arank-money) | PAY_MONEY | ANY | 750000 |
| 10 | [A Vote Of Absolute Confidence](Quest-arank-votes) | VOTE | ANY | 100 |
| 11 | [A Is For Absolutely Not!](Quest-arank-boss) | KILL_BOSS | A_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
arank:
  Display-Name: '&6Rank Exam > &dA'
  Description:
  - '&7Complete the A-Rank combat, magic and corruption examination.'
  - '&7Requires B-Rank access.'
  Icon: DIAMOND
  Slot: -1
  Sequential: true
  Permission-Tier: B
  Rank-Promotion: true
  Quests:
  - arank_wither_skeletons
  - arank_endermen
  - arank_brutes
  - arank_ravagers
  - arank_titans
  - arank_spells
  - arank_cores
  - arank_swords
  - arank_money
  - arank_votes
  - arank_boss
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
