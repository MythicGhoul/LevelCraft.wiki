# Ancient Problems Require Ancient Debris — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_debris`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Ancient Problems Require Ancient Debris |
| Type | MINE_BLOCK |
| Target | ANCIENT_DEBRIS |
| Amount | 256 |
| Quest-Line | srank |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; MINING: 6000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_debris:
  Display-Name: '&6&lAncient Problems Require Ancient Debris'
  Type: MINE_BLOCK
  Target: ANCIENT_DEBRIS
  Amount: 256
  Quest-Line: srank
  Line-Order: 4
  Permission-Tier: A
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 6000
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
