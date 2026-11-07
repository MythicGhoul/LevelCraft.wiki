# Stonebound Trials — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `mining`

- Dig deep.
- Master the mines.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Stonebound Trials |
| Icon | IRON_PICKAXE |
| Slot | 12 |
| Sequential | Yes |
| Permission-Tier | F |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [First Swing](Quest-mine1) | MINE_BLOCK | STONE | 10 |
| 2 | [Stone Scraper](Quest-mine2) | MINE_BLOCK | STONE | 25 |
| 3 | [Cave Hand](Quest-mine3) | MINE_BLOCK | STONE | 40 |
| 4 | [Pickaxe Apprentice](Quest-mine4) | MINE_BLOCK | ANY | 60 |
| 5 | [Ore Seeker](Quest-mine5) | MINE_BLOCK | ANY | 85 |
| 6 | [Deep Delver](Quest-mine6) | MINE_BLOCK | ANY | 110 |
| 7 | [Vein Breaker](Quest-mine7) | MINE_BLOCK | ANY | 140 |
| 8 | [Cavern Crusher](Quest-mine8) | MINE_BLOCK | ANY | 175 |
| 9 | [Heart Of The Mountain](Quest-mine9) | MINE_BLOCK | ANY | 210 |
| 10 | [Master Miner](Quest-mine10) | MINE_BLOCK | ANY | 250 |

## Exact questline configuration

```yaml
mining:
  Display-Name: '&7Stonebound Trials'
  Description:
  - Dig deep.
  - Master the mines.
  Icon: IRON_PICKAXE
  Slot: 12
  Sequential: true
  Permission-Tier: F
  Quests:
  - mine1
  - mine2
  - mine3
  - mine4
  - mine5
  - mine6
  - mine7
  - mine8
  - mine9
  - mine10
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
