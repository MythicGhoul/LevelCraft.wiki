# Corruption's Final Form — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_cores`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Corruption's Final Form |
| Type | CORRUPTION_CORE |
| Target | LEVEL_10 |
| Amount | 10 |
| Quest-Line | srank |
| Line-Order | 7 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 3500, EXPLORATION: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_cores:
  Display-Name: '&6&lCorruption''s Final Form'
  Type: CORRUPTION_CORE
  Target: LEVEL_10
  Amount: 10
  Quest-Line: srank
  Line-Order: 7
  Permission-Tier: A
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 3500
        EXPLORATION: 3500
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
