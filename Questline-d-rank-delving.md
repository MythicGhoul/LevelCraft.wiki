# D-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `d_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 29 |
| Sequential | Yes |
| Permission-Tier | D |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [D-Rank: Ironbound Reserve](Quest-d-delve-1) | MINE_BLOCK | IRON_ORE | 128 |
| 2 | [D-Rank: Goldvein Contract](Quest-d-delve-2) | MINE_BLOCK | GOLD_ORE | 64 |
| 3 | [D-Rank: Frontier Excavation](Quest-d-delve-3) | DIG_BLOCK | ANY | 512 |
| 4 | [D-Rank: Level 2 Core Purge](Quest-d-delve-4) | CORRUPTION_CORE | LEVEL_2 | 1 |

## Exact questline configuration

```yaml
d_rank_delving:
  Display-Name: '&fD-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 29
  Sequential: true
  Permission-Tier: D
  Quests:
  - d_delve_1
  - d_delve_2
  - d_delve_3
  - d_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
