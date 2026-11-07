# Ore Seeker — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `mine5`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Ore Seeker |
| Type | MINE_BLOCK |
| Target | ANY |
| Amount | 85 |
| Quest-Line | mining |
| Line-Order | 5 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; MINING: 475 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-mining)

## Full configuration record

```yaml
mine5:
  Display-Name: '&6Ore Seeker'
  Type: MINE_BLOCK
  Target: ANY
  Amount: 85
  Quest-Line: mining
  Line-Order: 5
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 475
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
