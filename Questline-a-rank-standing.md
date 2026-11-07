# A-Rank • Guild Merit — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `a_rank_standing`

- Votes, Vault contributions, magic mastery and a world-boss contract.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank • Guild Merit |
| Icon | EMERALD |
| Slot | 23 |
| Sequential | Yes |
| Permission-Tier | A |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [A-Rank: Voice of the Guild](Quest-a-standing-1) | VOTE | ANY | 75 |
| 2 | [A-Rank: Guild Contribution](Quest-a-standing-2) | PAY_MONEY | ANY | 200000 |
| 3 | [A-Rank: Tempest Mastery](Quest-a-standing-3) | CAST_SPELL | GREATER_LIGHTNING | 55 |
| 4 | [A-Rank: Infernal Titan Contract](Quest-a-standing-4) | KILL_BOSS | INFERNAL_TITAN | 1 |

## Exact questline configuration

```yaml
a_rank_standing:
  Display-Name: '&cA-Rank • Guild Merit'
  Description:
  - '&7Votes, Vault contributions, magic mastery and a world-boss contract.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: EMERALD
  Slot: 23
  Sequential: true
  Permission-Tier: A
  Quests:
  - a_standing_1
  - a_standing_2
  - a_standing_3
  - a_standing_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
