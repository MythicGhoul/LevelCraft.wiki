# A-Rank • Delving Mandates — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `a_rank_delving`

- Mining, excavation and corruption-core contracts.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank • Delving Mandates |
| Icon | DIAMOND_PICKAXE |
| Slot | 20 |
| Sequential | Yes |
| Permission-Tier | A |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [A-Rank: Netherite Mandate](Quest-a-delve-1) | MINE_BLOCK | ANCIENT_DEBRIS | 64 |
| 2 | [A-Rank: Emerald Sovereignty](Quest-a-delve-2) | MINE_BLOCK | EMERALD_ORE | 64 |
| 3 | [A-Rank: Royal Excavation](Quest-a-delve-3) | DIG_BLOCK | ANY | 2048 |
| 4 | [A-Rank: Level 7 Core Purge](Quest-a-delve-4) | CORRUPTION_CORE | LEVEL_7 | 1 |

## Exact questline configuration

```yaml
a_rank_delving:
  Display-Name: '&cA-Rank • Delving Mandates'
  Description:
  - '&7Mining, excavation and corruption-core contracts.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: DIAMOND_PICKAXE
  Slot: 20
  Sequential: true
  Permission-Tier: A
  Quests:
  - a_delve_1
  - a_delve_2
  - a_delve_3
  - a_delve_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
