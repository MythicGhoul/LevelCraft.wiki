# A-Rank: Infernal Cultivation — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_supply_2`

## Objective

- Complete the Guild order for 768 Nether Wart.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Infernal Cultivation |
| Icon | NETHER_WART |
| Type | HARVEST_CROP |
| Target | NETHER_WART |
| Amount | 768 |
| Quest-Line | a_rank_supply |
| Line-Order | 2 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 6250 |
| Skill-XP | Enabled: True; FARMING: 7800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-supply)

## Full configuration record

```yaml
a_supply_2:
  Display-Name: '&cA-Rank: Infernal Cultivation'
  Description:
  - '&7Complete the Guild order for &e768 Nether Wart&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_WART
  Type: HARVEST_CROP
  Target: NETHER_WART
  Amount: 768
  Quest-Line: a_rank_supply
  Line-Order: 2
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 6250
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 7800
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
