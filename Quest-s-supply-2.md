# S-Rank: Legendary Harvest — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_supply_2`

## Objective

- Complete the Guild order for 1200 Nether Wart.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Legendary Harvest |
| Icon | NETHER_WART |
| Type | HARVEST_CROP |
| Target | NETHER_WART |
| Amount | 1200 |
| Quest-Line | s_rank_supply |
| Line-Order | 2 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 10400 |
| Skill-XP | Enabled: True; FARMING: 13000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-supply)

## Full configuration record

```yaml
s_supply_2:
  Display-Name: '&4&lS-Rank: Legendary Harvest'
  Description:
  - '&7Complete the Guild order for &e1200 Nether Wart&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_WART
  Type: HARVEST_CROP
  Target: NETHER_WART
  Amount: 1200
  Quest-Line: s_rank_supply
  Line-Order: 2
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 10400
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 13000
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
