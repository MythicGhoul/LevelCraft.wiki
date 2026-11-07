# Corruption Has Peaked — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `arank_cores`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Corruption Has Peaked |
| Type | CORRUPTION_CORE |
| Target | LEVEL_7 |
| Amount | 5 |
| Quest-Line | arank |
| Line-Order | 7 |
| Permission-Tier | B |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 2500, EXPLORATION: 2500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-arank)

## Full configuration record

```yaml
arank_cores:
  Display-Name: '&d&lCorruption Has Peaked'
  Type: CORRUPTION_CORE
  Target: LEVEL_7
  Amount: 5
  Quest-Line: arank
  Line-Order: 7
  Permission-Tier: B
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2500
        EXPLORATION: 2500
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
