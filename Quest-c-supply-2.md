# C-Rank: Caravan Produce — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_supply_2`

## Objective

- Complete the Guild order for 384 Carrots.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Caravan Produce |
| Icon | CARROT |
| Type | HARVEST_CROP |
| Target | CARROTS |
| Amount | 384 |
| Quest-Line | c_rank_supply |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2100 |
| Skill-XP | Enabled: True; FARMING: 2600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-supply)

## Full configuration record

```yaml
c_supply_2:
  Display-Name: '&6C-Rank: Caravan Produce'
  Description:
  - '&7Complete the Guild order for &e384 Carrots&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CARROT
  Type: HARVEST_CROP
  Target: CARROTS
  Amount: 384
  Quest-Line: c_rank_supply
  Line-Order: 2
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2100
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 2600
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
