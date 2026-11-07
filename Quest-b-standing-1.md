# B-Rank: Voice of the Guild — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_standing_1`

## Objective

- Reach 50 lifetime votes through MythicVote.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Voice of the Guild |
| Icon | PAPER |
| Type | VOTE |
| Target | ANY |
| Amount | 50 |
| Quest-Line | b_rank_standing |
| Line-Order | 1 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3100 |
| Skill-XP | Enabled: True; EXPLORATION: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-standing)

## Full configuration record

```yaml
b_standing_1:
  Display-Name: '&9B-Rank: Voice of the Guild'
  Description:
  - '&7Reach &e50 lifetime votes&7 through MythicVote.'
  - '&8Complete this contract to advance the questline.'
  Icon: PAPER
  Type: VOTE
  Target: ANY
  Amount: 50
  Quest-Line: b_rank_standing
  Line-Order: 1
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3100
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 3500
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
