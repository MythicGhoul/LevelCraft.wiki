# S-Rank: Roads of the Realm — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_path_1`

## Objective

- Travel 65,000 blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Roads of the Realm |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 65000 |
| Quest-Line | s_rank_pathfinder |
| Line-Order | 1 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8000 |
| Skill-XP | Enabled: True; EXPLORATION: 10000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-pathfinder)

## Full configuration record

```yaml
s_path_1:
  Display-Name: '&4&lS-Rank: Roads of the Realm'
  Description:
  - '&7Travel &e65,000 blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 65000
  Quest-Line: s_rank_pathfinder
  Line-Order: 1
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8000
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
