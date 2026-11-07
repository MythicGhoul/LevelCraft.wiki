# This Is A Birch To Do — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_birch`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | This Is A Birch To Do |
| Type | CHOP_LOG |
| Target | BIRCH_LOG |
| Amount | 1000 |
| Quest-Line | brank |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 1750 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_birch:
  Display-Name: '&9&lThis Is A Birch To Do'
  Type: CHOP_LOG
  Target: BIRCH_LOG
  Amount: 1000
  Quest-Line: brank
  Line-Order: 2
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 1750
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
