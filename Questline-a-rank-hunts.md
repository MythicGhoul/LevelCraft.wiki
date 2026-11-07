# A-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `a_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 19 |
| Sequential | Yes |
| Permission-Tier | A |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [A-Rank: Evoker Eradication](Quest-a-hunt-1) | KILL_MOB | EVOKER | 65 |
| 2 | [A-Rank: Monument Breaker](Quest-a-hunt-2) | KILL_MOB | ELDER_GUARDIAN | 6 |
| 3 | [A-Rank: Siegebreaker](Quest-a-hunt-3) | KILL_MOB | RAVAGER | 24 |
| 4 | [A-Rank: Deep Dark Mandate](Quest-a-hunt-4) | KILL_MOB | WARDEN | 3 |

## Exact questline configuration

```yaml
a_rank_hunts:
  Display-Name: '&cA-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 19
  Sequential: true
  Permission-Tier: A
  Quests:
  - a_hunt_1
  - a_hunt_2
  - a_hunt_3
  - a_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
