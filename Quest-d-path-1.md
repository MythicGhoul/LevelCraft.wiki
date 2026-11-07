# D-Rank: Roads of the Realm — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_path_1`

## Objective

- Travel 7,000 blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Roads of the Realm |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 7000 |
| Quest-Line | d_rank_pathfinder |
| Line-Order | 1 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 900 |
| Skill-XP | Enabled: True; EXPLORATION: 1100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-pathfinder)

## Full configuration record

```yaml
d_path_1:
  Display-Name: '&fD-Rank: Roads of the Realm'
  Description:
  - '&7Travel &e7,000 blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 7000
  Quest-Line: d_rank_pathfinder
  Line-Order: 1
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 900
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
