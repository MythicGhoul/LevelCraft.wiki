# Guild Examination Fee — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `crank_money`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Guild Examination Fee |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 75000 |
| Quest-Line | crank |
| Line-Order | 9 |
| Permission-Tier | D |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: False; |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-crank)

## Full configuration record

```yaml
crank_money:
  Display-Name: '&e&lGuild Examination Fee'
  Type: PAY_MONEY
  Target: ANY
  Amount: 75000
  Quest-Line: crank
  Line-Order: 9
  Permission-Tier: D
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: false
      Rewards: {}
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
