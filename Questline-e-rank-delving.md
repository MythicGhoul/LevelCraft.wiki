# E-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `e_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 20 |
| Sequential | Yes |
| Permission-Tier | E |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [E-Rank: Coal Commission](Quest-e-delve-1) | MINE_BLOCK | COAL_ORE | 96 |
| 2 | [E-Rank: First Iron Order](Quest-e-delve-2) | MINE_BLOCK | IRON_ORE | 64 |
| 3 | [E-Rank: Roadwork Detail](Quest-e-delve-3) | DIG_BLOCK | ANY | 256 |
| 4 | [E-Rank: Level 1 Core Purge](Quest-e-delve-4) | CORRUPTION_CORE | LEVEL_1 | 1 |

## Exact questline configuration

```yaml
e_rank_delving:
  Display-Name: '&bE-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 20
  Sequential: true
  Permission-Tier: E
  Quests:
  - e_delve_1
  - e_delve_2
  - e_delve_3
  - e_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
