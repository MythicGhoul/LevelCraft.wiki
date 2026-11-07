# D-Rank: Voice of the Guild — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_standing_1`

## Objective

- Reach 15 lifetime votes through MythicVote.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Voice of the Guild |
| Icon | PAPER |
| Type | VOTE |
| Target | ANY |
| Amount | 15 |
| Quest-Line | d_rank_standing |
| Line-Order | 1 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1000 |
| Skill-XP | Enabled: True; EXPLORATION: 1100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-standing)

## Full configuration record

```yaml
d_standing_1:
  Display-Name: '&fD-Rank: Voice of the Guild'
  Description:
  - '&7Reach &e15 lifetime votes&7 through MythicVote.'
  - '&8Complete this contract to advance the questline.'
  Icon: PAPER
  Type: VOTE
  Target: ANY
  Amount: 15
  Quest-Line: d_rank_standing
  Line-Order: 1
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1000
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 1100
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: false
      Rewards: []
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
