# B-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `b_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 10 |
| Sequential | Yes |
| Permission-Tier | B |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [B-Rank: Fortress Cull](Quest-b-hunt-1) | KILL_MOB | WITHER_SKELETON | 120 |
| 2 | [B-Rank: Bastion Breach](Quest-b-hunt-2) | KILL_MOB | PIGLIN_BRUTE | 45 |
| 3 | [B-Rank: End City Sweep](Quest-b-hunt-3) | KILL_MOB | SHULKER | 60 |
| 4 | [B-Rank: Night-Sky Purge](Quest-b-hunt-4) | KILL_MOB | PHANTOM | 100 |

## Exact questline configuration

```yaml
b_rank_hunts:
  Display-Name: '&9B-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 10
  Sequential: true
  Permission-Tier: B
  Quests:
  - b_hunt_1
  - b_hunt_2
  - b_hunt_3
  - b_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
