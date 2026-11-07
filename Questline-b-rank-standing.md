# B-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `b_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 14 |
| Sequential | Yes |
| Permission-Tier | B |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [B-Rank: Voice of the Guild](Quest-b-standing-1) | VOTE | ANY | 50 |
| 2 | [B-Rank: Guild Contribution](Quest-b-standing-2) | PAY_MONEY | ANY | 100000 |
| 3 | [B-Rank: Greater Flame Mastery](Quest-b-standing-3) | CAST_SPELL | GREATER_FIRE | 40 |
| 4 | [B-Rank: Frost Warden Contract](Quest-b-standing-4) | KILL_BOSS | FROST_WARDEN | 1 |

## Exact questline configuration

```yaml
b_rank_standing:
  Display-Name: '&9B-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 14
  Sequential: true
  Permission-Tier: B
  Quests:
  - b_standing_1
  - b_standing_2
  - b_standing_3
  - b_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
