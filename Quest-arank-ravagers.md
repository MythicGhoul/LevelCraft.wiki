# Ravaging Reviews — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `arank_ravagers`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Ravaging Reviews |
| Type | KILL_MOB |
| Target | RAVAGER |
| Amount | 50 |
| Quest-Line | arank |
| Line-Order | 4 |
| Permission-Tier | B |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 5000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-arank)

## Full configuration record

```yaml
arank_ravagers:
  Display-Name: '&d&lRavaging Reviews'
  Type: KILL_MOB
  Target: RAVAGER
  Amount: 50
  Quest-Line: arank
  Line-Order: 4
  Permission-Tier: B
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 5000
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
