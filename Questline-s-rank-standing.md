# S-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `s_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 32 |
| Sequential | Yes |
| Permission-Tier | S |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [S-Rank: Voice of the Guild](Quest-s-standing-1) | VOTE | ANY | 100 |
| 2 | [S-Rank: Guild Contribution](Quest-s-standing-2) | PAY_MONEY | ANY | 400000 |
| 3 | [S-Rank: Absolute Frost Mastery](Quest-s-standing-3) | CAST_SPELL | GREATER_ICE | 80 |
| 4 | [S-Rank: Demon King Contract](Quest-s-standing-4) | KILL_BOSS | DEMON_KING | 1 |

## Exact questline configuration

```yaml
s_rank_standing:
  Display-Name: '&4&lS-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 32
  Sequential: true
  Permission-Tier: S
  Quests:
  - s_standing_1
  - s_standing_2
  - s_standing_3
  - s_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
