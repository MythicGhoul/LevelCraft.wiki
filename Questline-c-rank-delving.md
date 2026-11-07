# C-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `c_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 38 |
| Sequential | Yes |
| Permission-Tier | C |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [C-Rank: Redstone Mandate](Quest-c-delve-1) | MINE_BLOCK | REDSTONE_ORE | 256 |
| 2 | [C-Rank: Diamond Authority](Quest-c-delve-2) | MINE_BLOCK | DIAMOND_ORE | 48 |
| 3 | [C-Rank: Guild Earthworks](Quest-c-delve-3) | DIG_BLOCK | ANY | 1024 |
| 4 | [C-Rank: Level 3 Core Purge](Quest-c-delve-4) | CORRUPTION_CORE | LEVEL_3 | 1 |

## Exact questline configuration

```yaml
c_rank_delving:
  Display-Name: '&6C-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 38
  Sequential: true
  Permission-Tier: C
  Quests:
  - c_delve_1
  - c_delve_2
  - c_delve_3
  - c_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
