# B-Rank: Roads of the Realm — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_path_1`

## Objective

- Travel 24,000 blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Roads of the Realm |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 24000 |
| Quest-Line | b_rank_pathfinder |
| Line-Order | 1 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2800 |
| Skill-XP | Enabled: True; EXPLORATION: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-pathfinder)

## Full configuration record

```yaml
b_path_1:
  Display-Name: '&9B-Rank: Roads of the Realm'
  Description:
  - '&7Travel &e24,000 blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 24000
  Quest-Line: b_rank_pathfinder
  Line-Order: 1
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2800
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
