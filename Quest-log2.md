# Splintered Beginnings — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `log2`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Splintered Beginnings |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 25 |
| Quest-Line | lumberjack |
| Line-Order | 2 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 150 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-lumberjack)

## Full configuration record

```yaml
log2:
  Display-Name: '&6Splintered Beginnings'
  Type: CHOP_LOG
  Target: ANY
  Amount: 25
  Quest-Line: lumberjack
  Line-Order: 2
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 150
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
