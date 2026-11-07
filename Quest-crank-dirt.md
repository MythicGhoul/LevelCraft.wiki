# Time To Get Dirty ;) — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `crank_dirt`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Time To Get Dirty ;) |
| Type | DIG_BLOCK |
| Target | DIRT |
| Amount | 1500 |
| Quest-Line | crank |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; EXCAVATION: 2000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-crank)

## Full configuration record

```yaml
crank_dirt:
  Display-Name: '&b&lTime To Get Dirty ;)'
  Type: DIG_BLOCK
  Target: DIRT
  Amount: 1500
  Quest-Line: crank
  Line-Order: 4
  Permission-Tier: D
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        EXCAVATION: 2000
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
