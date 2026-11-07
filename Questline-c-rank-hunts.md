# C-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `c_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 37 |
| Sequential | Yes |
| Permission-Tier | C |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [C-Rank: Raid Suppression](Quest-c-hunt-1) | KILL_MOB | PILLAGER | 100 |
| 2 | [C-Rank: Axe Guard](Quest-c-hunt-2) | KILL_MOB | VINDICATOR | 55 |
| 3 | [C-Rank: Blazing Incursion](Quest-c-hunt-3) | KILL_MOB | BLAZE | 90 |
| 4 | [C-Rank: Temple Watch](Quest-c-hunt-4) | KILL_MOB | GUARDIAN | 75 |

## Exact questline configuration

```yaml
c_rank_hunts:
  Display-Name: '&6C-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 37
  Sequential: true
  Permission-Tier: C
  Quests:
  - c_hunt_1
  - c_hunt_2
  - c_hunt_3
  - c_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
