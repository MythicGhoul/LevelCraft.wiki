# C-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `c_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 41 |
| Sequential | Yes |
| Permission-Tier | C |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [C-Rank: Voice of the Guild](Quest-c-standing-1) | VOTE | ANY | 30 |
| 2 | [C-Rank: Guild Contribution](Quest-c-standing-2) | PAY_MONEY | ANY | 50000 |
| 3 | [C-Rank: Frost Discipline](Quest-c-standing-3) | CAST_SPELL | ICE | 45 |
| 4 | [C-Rank: Frostfang Huntmaster Contract](Quest-c-standing-4) | KILL_BOSS | FROSTFANG_HUNTMASTER | 1 |

## Exact questline configuration

```yaml
c_rank_standing:
  Display-Name: '&6C-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 41
  Sequential: true
  Permission-Tier: C
  Quests:
  - c_standing_1
  - c_standing_2
  - c_standing_3
  - c_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
