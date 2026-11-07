# D-Rank: Ironbound Reserve — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_delve_1`

## Objective

- Mine 128 Iron Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Ironbound Reserve |
| Icon | IRON_BLOCK |
| Type | MINE_BLOCK |
| Target | IRON_ORE |
| Amount | 128 |
| Quest-Line | d_rank_delving |
| Line-Order | 1 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1050 |
| Skill-XP | Enabled: True; MINING: 1265 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-delving)

## Full configuration record

```yaml
d_delve_1:
  Display-Name: '&fD-Rank: Ironbound Reserve'
  Description:
  - '&7Mine &e128 Iron Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: IRON_BLOCK
  Type: MINE_BLOCK
  Target: IRON_ORE
  Amount: 128
  Quest-Line: d_rank_delving
  Line-Order: 1
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1050
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 1265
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
