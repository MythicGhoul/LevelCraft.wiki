# Rank Exam > D — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `drank`

- Complete the D-Rank mining and smelting examination.
- Requires E-Rank access.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > D |
| Icon | IRON_INGOT |
| Slot | -1 |
| Sequential | Yes |
| Permission-Tier | E |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [I'm Too Stoned For This](Quest-drank-mine-any) | MINE_BLOCK | ANY | 5000 |
| 2 | [It's Coal-d Down Here](Quest-drank-coal) | MINE_BLOCK | COAL_ORE | 256 |
| 3 | [There's No Iron-ic Name For This One](Quest-drank-iron) | MINE_BLOCK | IRON_ORE | 128 |
| 4 | [Least I Ain't A Gold Digger](Quest-drank-gold) | MINE_BLOCK | GOLD_ORE | 64 |
| 5 | [I Think I Might Die-Mon](Quest-drank-diamond) | MINE_BLOCK | DIAMOND_ORE | 32 |
| 6 | [Why Is All This Old Trash Down Here?!](Quest-drank-debris) | MINE_BLOCK | ANCIENT_DEBRIS | 16 |
| 7 | [Okay Yeah, This One Is Iron-ic](Quest-drank-smelt-iron) | SMELT_ITEM | IRON_INGOT | 128 |
| 8 | [I Feel Like A Piglin](Quest-drank-smelt-gold) | SMELT_ITEM | GOLD_INGOT | 64 |
| 9 | [I've Nether Seen Scrap Like This](Quest-drank-smelt-scrap) | SMELT_ITEM | NETHERITE_SCRAP | 16 |
| 10 | [Guild Examination Fee](Quest-drank-money) | PAY_MONEY | ANY | 25000 |
| 11 | [A Vote For D-Rank](Quest-drank-votes) | VOTE | ANY | 20 |
| 12 | [D Stands For Don't Touch MEE!!](Quest-drank-boss) | KILL_BOSS | D_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
drank:
  Display-Name: '&6Rank Exam > &2D'
  Description:
  - '&7Complete the D-Rank mining and smelting examination.'
  - '&7Requires E-Rank access.'
  Icon: IRON_INGOT
  Slot: -1
  Sequential: true
  Permission-Tier: E
  Rank-Promotion: true
  Quests:
  - drank_mine_any
  - drank_coal
  - drank_iron
  - drank_gold
  - drank_diamond
  - drank_debris
  - drank_smelt_iron
  - drank_smelt_gold
  - drank_smelt_scrap
  - drank_money
  - drank_votes
  - drank_boss
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
