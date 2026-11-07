# D-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `d_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 28 |
| Sequential | Yes |
| Permission-Tier | D |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [D-Rank: Desert Purge](Quest-d-hunt-1) | KILL_MOB | HUSK | 80 |
| 2 | [D-Rank: Sunken Patrol](Quest-d-hunt-2) | KILL_MOB | DROWNED | 65 |
| 3 | [D-Rank: Night Eyes](Quest-d-hunt-3) | KILL_MOB | ENDERMAN | 50 |
| 4 | [D-Rank: Coven Breaker](Quest-d-hunt-4) | KILL_MOB | WITCH | 35 |

## Exact questline configuration

```yaml
d_rank_hunts:
  Display-Name: '&fD-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 28
  Sequential: true
  Permission-Tier: D
  Quests:
  - d_hunt_1
  - d_hunt_2
  - d_hunt_3
  - d_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
