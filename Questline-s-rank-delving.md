# S-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `s_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 29 |
| Sequential | Yes |
| Permission-Tier | S |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [S-Rank: Mythic Netherite Reserve](Quest-s-delve-1) | MINE_BLOCK | ANCIENT_DEBRIS | 128 |
| 2 | [S-Rank: Obsidian Dominion](Quest-s-delve-2) | MINE_BLOCK | OBSIDIAN | 512 |
| 3 | [S-Rank: Worldshaper Contract](Quest-s-delve-3) | DIG_BLOCK | ANY | 4096 |
| 4 | [S-Rank: Level 10 Core Purge](Quest-s-delve-4) | CORRUPTION_CORE | LEVEL_10 | 1 |

## Exact questline configuration

```yaml
s_rank_delving:
  Display-Name: '&4&lS-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 29
  Sequential: true
  Permission-Tier: S
  Quests:
  - s_delve_1
  - s_delve_2
  - s_delve_3
  - s_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
