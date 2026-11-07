# E-Rank: Voice of the Guild — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_standing_1`

## Objective

- Reach 5 lifetime votes through MythicVote.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Voice of the Guild |
| Icon | PAPER |
| Type | VOTE |
| Target | ANY |
| Amount | 5 |
| Quest-Line | e_rank_standing |
| Line-Order | 1 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 550 |
| Skill-XP | Enabled: True; EXPLORATION: 600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-standing)

## Full configuration record

```yaml
e_standing_1:
  Display-Name: '&bE-Rank: Voice of the Guild'
  Description:
  - '&7Reach &e5 lifetime votes&7 through MythicVote.'
  - '&8Complete this contract to advance the questline.'
  Icon: PAPER
  Type: VOTE
  Target: ANY
  Amount: 5
  Quest-Line: e_rank_standing
  Line-Order: 1
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 550
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 600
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
