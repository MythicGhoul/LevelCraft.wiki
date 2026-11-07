# S-Rank: Voice of the Guild — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_standing_1`

## Objective

- Reach 100 lifetime votes through MythicVote.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Voice of the Guild |
| Icon | PAPER |
| Type | VOTE |
| Target | ANY |
| Amount | 100 |
| Quest-Line | s_rank_standing |
| Line-Order | 1 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8800 |
| Skill-XP | Enabled: True; EXPLORATION: 10000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-standing)

## Full configuration record

```yaml
s_standing_1:
  Display-Name: '&4&lS-Rank: Voice of the Guild'
  Description:
  - '&7Reach &e100 lifetime votes&7 through MythicVote.'
  - '&8Complete this contract to advance the questline.'
  Icon: PAPER
  Type: VOTE
  Target: ANY
  Amount: 100
  Quest-Line: s_rank_standing
  Line-Order: 1
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8800
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 10000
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
