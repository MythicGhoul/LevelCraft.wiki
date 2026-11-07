# Woodcutting Skill — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `woodsman`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Woodcutting Skill |
| Type | CHOP_LOG |
| Target | OAK_LOG |
| Amount | 10 |
| Quest-Line | starter |
| Line-Order | 1 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 50 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-starter)

## Full configuration record

```yaml
woodsman:
  Display-Name: '&6Woodcutting Skill'
  Type: CHOP_LOG
  Target: OAK_LOG
  Amount: 10
  Quest-Line: starter
  Line-Order: 1
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 50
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
