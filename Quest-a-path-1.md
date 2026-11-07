# A-Rank: Roads of the Realm — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_path_1`

## Objective

- Travel 40,000 blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Roads of the Realm |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 40000 |
| Quest-Line | a_rank_pathfinder |
| Line-Order | 1 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4800 |
| Skill-XP | Enabled: True; EXPLORATION: 6000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-pathfinder)

## Full configuration record

```yaml
a_path_1:
  Display-Name: '&cA-Rank: Roads of the Realm'
  Description:
  - '&7Travel &e40,000 blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 40000
  Quest-Line: a_rank_pathfinder
  Line-Order: 1
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 4800
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 6000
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
