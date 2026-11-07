# Milling About — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `erank_harvest1`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Milling About |
| Type | HARVEST_CROP |
| Target | WHEAT |
| Amount | 30 |
| Quest-Line | erank |
| Line-Order | 1 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; FARMING: 300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-erank)

## Full configuration record

```yaml
erank_harvest1:
  Display-Name: '&b&lMilling About'
  Type: HARVEST_CROP
  Target: WHEAT
  Amount: 30
  Quest-Line: erank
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
        FARMING: 300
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
