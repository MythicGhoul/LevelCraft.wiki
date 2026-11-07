# D-Rank: Goldvein Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_delve_2`

## Objective

- Mine 64 Gold Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Goldvein Contract |
| Icon | GOLD_INGOT |
| Type | MINE_BLOCK |
| Target | GOLD_ORE |
| Amount | 64 |
| Quest-Line | d_rank_delving |
| Line-Order | 2 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1250 |
| Skill-XP | Enabled: True; MINING: 1540 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-delving)

## Full configuration record

```yaml
d_delve_2:
  Display-Name: '&fD-Rank: Goldvein Contract'
  Description:
  - '&7Mine &e64 Gold Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLD_INGOT
  Type: MINE_BLOCK
  Target: GOLD_ORE
  Amount: 64
  Quest-Line: d_rank_delving
  Line-Order: 2
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1250
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 1540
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
