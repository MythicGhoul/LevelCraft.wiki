# Mythic Harvestlord — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `mythicharvest`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Mythic Harvestlord |
| Type | HARVEST_CROP |
| Target | NETHER_WART |
| Amount | 750 |
| Quest-Line | greenthumb |
| Line-Order | 10 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; FARMING: 1500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-greenthumb)

## Full configuration record

```yaml
mythicharvest:
  Display-Name: '&aMythic Harvestlord'
  Type: HARVEST_CROP
  Target: NETHER_WART
  Amount: 750
  Quest-Line: greenthumb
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
        FARMING: 1500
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
