# E-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `e_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 23 |
| Sequential | Yes |
| Permission-Tier | E |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [E-Rank: Voice of the Guild](Quest-e-standing-1) | VOTE | ANY | 5 |
| 2 | [E-Rank: Guild Contribution](Quest-e-standing-2) | PAY_MONEY | ANY | 10000 |
| 3 | [E-Rank: Flame Discipline](Quest-e-standing-3) | CAST_SPELL | FLAME | 20 |
| 4 | [E-Rank: Gravebound Champion Contract](Quest-e-standing-4) | KILL_BOSS | GRAVEBOUND_CHAMPION | 1 |

## Exact questline configuration

```yaml
e_rank_standing:
  Display-Name: '&bE-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 23
  Sequential: true
  Permission-Tier: E
  Quests:
  - e_standing_1
  - e_standing_2
  - e_standing_3
  - e_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
