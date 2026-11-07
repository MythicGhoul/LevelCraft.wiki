# Real Men Use Pink — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_cherry`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Real Men Use Pink |
| Type | CHOP_LOG |
| Target | CHERRY_LOG |
| Amount | 1500 |
| Quest-Line | brank |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 2250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_cherry:
  Display-Name: '&9&lReal Men Use Pink'
  Type: CHOP_LOG
  Target: CHERRY_LOG
  Amount: 1500
  Quest-Line: brank
  Line-Order: 4
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 2250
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
