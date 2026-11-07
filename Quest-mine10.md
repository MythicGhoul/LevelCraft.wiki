# Master Miner — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `mine10`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Master Miner |
| Type | MINE_BLOCK |
| Target | ANY |
| Amount | 250 |
| Quest-Line | mining |
| Line-Order | 10 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; MINING: 1800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-mining)

## Full configuration record

```yaml
mine10:
  Display-Name: '&6Master Miner'
  Type: MINE_BLOCK
  Target: ANY
  Amount: 250
  Quest-Line: mining
  Line-Order: 10
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 1800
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
