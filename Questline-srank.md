# Rank Exam > S — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `srank`

- Complete the final mastery examination.
- Requires A-Rank access.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > S |
| Icon | NETHER_STAR |
| Slot | -1 |
| Sequential | Yes |
| Permission-Tier | A |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Warden Your Step](Quest-srank-wardens) | KILL_MOB | WARDEN | 10 |
| 2 | [Withering Heights](Quest-srank-wither-skeletons) | KILL_MOB | WITHER_SKELETON | 500 |
| 3 | [This Boss Again?!](Quest-srank-titans) | KILL_BOSS | INFERNAL_TITAN | 5 |
| 4 | [Ancient Problems Require Ancient Debris](Quest-srank-debris) | MINE_BLOCK | ANCIENT_DEBRIS | 256 |
| 5 | [Netherite Or Never](Quest-srank-swords) | SMITH_ITEM | NETHERITE_SWORD | 25 |
| 6 | [I Cast Everything](Quest-srank-spells) | CAST_SPELL | ANY | 1500 |
| 7 | [Corruption's Final Form](Quest-srank-cores) | CORRUPTION_CORE | LEVEL_10 | 10 |
| 8 | [Around The World And Back Again](Quest-srank-travel) | WALK_DISTANCE | ANY | 100000 |
| 9 | [Raid, Rinse, Repeat](Quest-srank-raids) | STATISTIC | RAID_WIN | 25 |
| 10 | [The Guild Owns My Wallet](Quest-srank-money) | PAY_MONEY | ANY | 2000000 |
| 11 | [The People Have Spoken](Quest-srank-votes) | VOTE | ANY | 150 |
| 12 | [S Is For Send Help!](Quest-srank-boss) | KILL_BOSS | S_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
srank:
  Display-Name: '&6Rank Exam > &6S'
  Description:
  - '&7Complete the final mastery examination.'
  - '&7Requires A-Rank access.'
  Icon: NETHER_STAR
  Slot: -1
  Sequential: true
  Permission-Tier: A
  Rank-Promotion: true
  Quests:
  - srank_wardens
  - srank_wither_skeletons
  - srank_titans
  - srank_debris
  - srank_swords
  - srank_spells
  - srank_cores
  - srank_travel
  - srank_raids
  - srank_money
  - srank_votes
  - srank_boss
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
