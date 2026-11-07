# A Small Guild Donation... Apparently — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `arank_money`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | A Small Guild Donation... Apparently |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 750000 |
| Quest-Line | arank |
| Line-Order | 9 |
| Permission-Tier | B |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: False; |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-arank)

## Full configuration record

```yaml
arank_money:
  Display-Name: '&e&lA Small Guild Donation... Apparently'
  Type: PAY_MONEY
  Target: ANY
  Amount: 750000
  Quest-Line: arank
  Line-Order: 9
  Permission-Tier: B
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
