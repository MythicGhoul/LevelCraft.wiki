# D-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `d_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 32 |
| Sequential | Yes |
| Permission-Tier | D |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [D-Rank: Voice of the Guild](Quest-d-standing-1) | VOTE | ANY | 15 |
| 2 | [D-Rank: Guild Contribution](Quest-d-standing-2) | PAY_MONEY | ANY | 25000 |
| 3 | [D-Rank: Storm Discipline](Quest-d-standing-3) | CAST_SPELL | LIGHTNING | 30 |
| 4 | [D-Rank: Dune Reaver Contract](Quest-d-standing-4) | KILL_BOSS | DUNE_REAVER | 1 |

## Exact questline configuration

```yaml
d_rank_standing:
  Display-Name: '&fD-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 32
  Sequential: true
  Permission-Tier: D
  Quests:
  - d_standing_1
  - d_standing_2
  - d_standing_3
  - d_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
