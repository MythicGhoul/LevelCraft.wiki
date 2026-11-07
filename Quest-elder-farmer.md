# Elder Farmer — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `elder_farmer`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Elder Farmer |
| Type | HARVEST_CROP |
| Target | BEETROOTS |
| Amount | 500 |
| Quest-Line | greenthumb |
| Line-Order | 9 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; FARMING: 500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-greenthumb)

## Full configuration record

```yaml
elder_farmer:
  Display-Name: '&aElder Farmer'
  Type: HARVEST_CROP
  Target: BEETROOTS
  Amount: 500
  Quest-Line: greenthumb
  Line-Order: 9
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 500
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
