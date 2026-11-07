# E-Rank: Roads of the Realm — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_path_1`

## Objective

- Travel 3,500 blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Roads of the Realm |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 3500 |
| Quest-Line | e_rank_pathfinder |
| Line-Order | 1 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 500 |
| Skill-XP | Enabled: True; EXPLORATION: 600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-pathfinder)

## Full configuration record

```yaml
e_path_1:
  Display-Name: '&bE-Rank: Roads of the Realm'
  Description:
  - '&7Travel &e3,500 blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 3500
  Quest-Line: e_rank_pathfinder
  Line-Order: 1
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 500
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
