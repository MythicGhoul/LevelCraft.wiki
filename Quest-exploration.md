# A New Journey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `exploration`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | A New Journey |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 300 |
| Quest-Line | starter |
| Line-Order | 3 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; EXPLORATION: 50 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-starter)

## Full configuration record

```yaml
exploration:
  Display-Name: A New Journey
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 300
  Quest-Line: starter
  Line-Order: 3
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 50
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
