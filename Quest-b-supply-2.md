# B-Rank: Alchemical Stores — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_supply_2`

## Objective

- Complete the Guild order for 512 Nether Wart.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Alchemical Stores |
| Icon | NETHER_WART |
| Type | HARVEST_CROP |
| Target | NETHER_WART |
| Amount | 512 |
| Quest-Line | b_rank_supply |
| Line-Order | 2 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3650 |
| Skill-XP | Enabled: True; FARMING: 4550 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-supply)

## Full configuration record

```yaml
b_supply_2:
  Display-Name: '&9B-Rank: Alchemical Stores'
  Description:
  - '&7Complete the Guild order for &e512 Nether Wart&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_WART
  Type: HARVEST_CROP
  Target: NETHER_WART
  Amount: 512
  Quest-Line: b_rank_supply
  Line-Order: 2
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3650
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 4550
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
