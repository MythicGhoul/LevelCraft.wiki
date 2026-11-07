# Why Is All This Old Trash Down Here?! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `drank_debris`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Why Is All This Old Trash Down Here?! |
| Type | MINE_BLOCK |
| Target | ANCIENT_DEBRIS |
| Amount | 16 |
| Quest-Line | drank |
| Line-Order | 6 |
| Permission-Tier | E |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; MINING: 2000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-drank)

## Full configuration record

```yaml
drank_debris:
  Display-Name: '&2&lWhy Is All This Old Trash Down Here?!'
  Type: MINE_BLOCK
  Target: ANCIENT_DEBRIS
  Amount: 16
  Quest-Line: drank
  Line-Order: 6
  Permission-Tier: E
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 2000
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
