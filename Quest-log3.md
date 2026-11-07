# Woodland Worker — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `log3`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Woodland Worker |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 40 |
| Quest-Line | lumberjack |
| Line-Order | 3 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-lumberjack)

## Full configuration record

```yaml
log3:
  Display-Name: '&6Woodland Worker'
  Type: CHOP_LOG
  Target: ANY
  Amount: 40
  Quest-Line: lumberjack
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
        WOODCUTTING: 250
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
