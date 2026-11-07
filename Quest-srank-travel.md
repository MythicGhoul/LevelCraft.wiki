# Around The World And Back Again — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_travel`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Around The World And Back Again |
| Type | WALK_DISTANCE |
| Target | ANY |
| Amount | 100000 |
| Quest-Line | srank |
| Line-Order | 8 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; EXPLORATION: 6500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_travel:
  Display-Name: '&6&lAround The World And Back Again'
  Type: WALK_DISTANCE
  Target: ANY
  Amount: 100000
  Quest-Line: srank
  Line-Order: 8
  Permission-Tier: A
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 6500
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
