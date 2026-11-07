# B-Rank: Diamond War Chest — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_delve_1`

## Objective

- Mine 96 Diamond Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Diamond War Chest |
| Icon | DIAMOND_BLOCK |
| Type | MINE_BLOCK |
| Target | DIAMOND_ORE |
| Amount | 96 |
| Quest-Line | b_rank_delving |
| Line-Order | 1 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3200 |
| Skill-XP | Enabled: True; MINING: 4025 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-delving)

## Full configuration record

```yaml
b_delve_1:
  Display-Name: '&9B-Rank: Diamond War Chest'
  Description:
  - '&7Mine &e96 Diamond Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: DIAMOND_BLOCK
  Type: MINE_BLOCK
  Target: DIAMOND_ORE
  Amount: 96
  Quest-Line: b_rank_delving
  Line-Order: 1
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3200
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 4025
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
