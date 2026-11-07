# E-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `e_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 19 |
| Sequential | Yes |
| Permission-Tier | E |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [E-Rank: Crypt Clearance](Quest-e-hunt-1) | KILL_MOB | ZOMBIE | 50 |
| 2 | [E-Rank: Bone Patrol](Quest-e-hunt-2) | KILL_MOB | SKELETON | 40 |
| 3 | [E-Rank: Webbed Roads](Quest-e-hunt-3) | KILL_MOB | SPIDER | 40 |
| 4 | [E-Rank: Powder Watch](Quest-e-hunt-4) | KILL_MOB | CREEPER | 30 |

## Exact questline configuration

```yaml
e_rank_hunts:
  Display-Name: '&bE-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 19
  Sequential: true
  Permission-Tier: E
  Quests:
  - e_hunt_1
  - e_hunt_2
  - e_hunt_3
  - e_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
