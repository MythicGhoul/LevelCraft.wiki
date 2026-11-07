# F-Rank: Road Runner — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_road_runner`

## Objective

- Travel 1,000 blocks while exploring the realm.
- Patrol the roads and report anything unusual.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Road Runner |
| Icon | LEATHER_BOOTS |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 1000 |
| Quest-Line | f_rank_errands |
| Line-Order | 12 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 50 |
| Skill-XP | Enabled: True; EXPLORATION: 80 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_road_runner:
  Display-Name: '&7F-Rank: Road Runner'
  Description:
  - '&7Travel &b1,000 blocks &7while exploring the realm.'
  - '&8Patrol the roads and report anything unusual.'
  Icon: LEATHER_BOOTS
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 1000
  Quest-Line: f_rank_errands
  Line-Order: 12
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 50
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 80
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
