# B-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `b_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 11 |
| Sequential | Yes |
| Permission-Tier | B |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [B-Rank: Diamond War Chest](Quest-b-delve-1) | MINE_BLOCK | DIAMOND_ORE | 96 |
| 2 | [B-Rank: Ancient Fragments](Quest-b-delve-2) | MINE_BLOCK | ANCIENT_DEBRIS | 32 |
| 3 | [B-Rank: Soul Valley Works](Quest-b-delve-3) | DIG_BLOCK | SOUL_SAND | 1024 |
| 4 | [B-Rank: Level 5 Core Purge](Quest-b-delve-4) | CORRUPTION_CORE | LEVEL_5 | 1 |

## Exact questline configuration

```yaml
b_rank_delving:
  Display-Name: '&9B-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 11
  Sequential: true
  Permission-Tier: B
  Quests:
  - b_delve_1
  - b_delve_2
  - b_delve_3
  - b_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
