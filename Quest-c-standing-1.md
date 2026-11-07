# C-Rank: Voice of the Guild — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_standing_1`

## Objective

- Reach 30 lifetime votes through MythicVote.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Voice of the Guild |
| Icon | PAPER |
| Type | VOTE |
| Target | ANY |
| Amount | 30 |
| Quest-Line | c_rank_standing |
| Line-Order | 1 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1750 |
| Skill-XP | Enabled: True; EXPLORATION: 2000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-standing)

## Full configuration record

```yaml
c_standing_1:
  Display-Name: '&6C-Rank: Voice of the Guild'
  Description:
  - '&7Reach &e30 lifetime votes&7 through MythicVote.'
  - '&8Complete this contract to advance the questline.'
  Icon: PAPER
  Type: VOTE
  Target: ANY
  Amount: 30
  Quest-Line: c_rank_standing
  Line-Order: 1
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1750
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 2000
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
