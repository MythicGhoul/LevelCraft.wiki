# New Life — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `start_farm`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | New Life |
| Type | HARVEST_CROP |
| Target | WHEAT |
| Amount | 10 |
| Quest-Line | starter |
| Line-Order | 7 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; FARMING: 150 |
| Items | Enabled: True; WHEAT:6 |
| Commands | Enabled: False; None |

[Return to questline](Questline-starter)

## Full configuration record

```yaml
start_farm:
  Display-Name: '&aNew Life'
  Type: HARVEST_CROP
  Target: WHEAT
  Amount: 10
  Quest-Line: starter
  Line-Order: 7
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 150
    Items:
      Enabled: true
      Rewards:
      - WHEAT:6
    Commands:
      Enabled: false
      Rewards: []
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
