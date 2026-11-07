# S-Rank • Guild Hunt Contracts — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `s_rank_hunts`

- Combat assignments against increasingly dangerous creatures.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank • Guild Hunt Contracts |
| Icon | NETHERITE_SWORD |
| Slot | 28 |
| Sequential | Yes |
| Permission-Tier | S |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [S-Rank: Nether Legion](Quest-s-hunt-1) | KILL_MOB | WITHER_SKELETON | 300 |
| 2 | [S-Rank: Void Extermination](Quest-s-hunt-2) | KILL_MOB | ENDERMAN | 350 |
| 3 | [S-Rank: Silence the Deep](Quest-s-hunt-3) | KILL_MOB | WARDEN | 6 |
| 4 | [S-Rank: Wither Extinction](Quest-s-hunt-4) | KILL_MOB | WITHER | 4 |

## Exact questline configuration

```yaml
s_rank_hunts:
  Display-Name: '&4&lS-Rank • Guild Hunt Contracts'
  Description:
  - '&7Combat assignments against increasingly dangerous creatures.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: NETHERITE_SWORD
  Slot: 28
  Sequential: true
  Permission-Tier: S
  Quests:
  - s_hunt_1
  - s_hunt_2
  - s_hunt_3
  - s_hunt_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
