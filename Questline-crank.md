# Rank Exam > C — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `crank`

- Complete the C-Rank excavation and exploration examination.
- Requires D-Rank access.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > C |
| Icon | GOLD_INGOT |
| Slot | -1 |
| Sequential | Yes |
| Permission-Tier | D |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [This Is A Rocky Start](Quest-crank-gravel) | DIG_BLOCK | GRAVEL | 500 |
| 2 | [At Least I'm Not So Soulless Now](Quest-crank-soul-sand) | DIG_BLOCK | SOUL_SAND | 750 |
| 3 | [Of Course It Is Called Touch Grass](Quest-crank-grass) | DIG_BLOCK | GRASS_BLOCK | 1000 |
| 4 | [Time To Get Dirty ;)](Quest-crank-dirt) | DIG_BLOCK | DIRT | 1500 |
| 5 | [Don't Fall In](Quest-crank-chests) | STATISTIC | CHEST_OPENED | 1500 |
| 6 | [It Needs Some WD40 Now](Quest-crank-doors) | STATISTIC | DOORS_OPENED | 2000 |
| 7 | [On The Road Again](Quest-crank-travel) | WALK_DISTANCE | ANY | 5000 |
| 8 | [It's Too Early For Them There Horns!](Quest-crank-raids) | STATISTIC | RAID_WIN | 10 |
| 9 | [Guild Examination Fee](Quest-crank-money) | PAY_MONEY | ANY | 75000 |
| 10 | [A Vote For C-Rank](Quest-crank-votes) | VOTE | ANY | 40 |
| 11 | [C Is For Crap, I'm Screwed!](Quest-crank-boss) | KILL_BOSS | C_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
crank:
  Display-Name: '&6Rank Exam > &bC'
  Description:
  - '&7Complete the C-Rank excavation and exploration examination.'
  - '&7Requires D-Rank access.'
  Icon: GOLD_INGOT
  Slot: -1
  Sequential: true
  Permission-Tier: D
  Rank-Promotion: true
  Quests:
  - crank_gravel
  - crank_soul_sand
  - crank_grass
  - crank_dirt
  - crank_chests
  - crank_doors
  - crank_travel
  - crank_raids
  - crank_money
  - crank_votes
  - crank_boss
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
