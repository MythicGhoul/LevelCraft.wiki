# C-Rank: Diamond Authority — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_delve_2`

## Objective

- Mine 48 Diamond Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Diamond Authority |
| Icon | DIAMOND |
| Type | MINE_BLOCK |
| Target | DIAMOND_ORE |
| Amount | 48 |
| Quest-Line | c_rank_delving |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2250 |
| Skill-XP | Enabled: True; MINING: 2800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-delving)

## Full configuration record

```yaml
c_delve_2:
  Display-Name: '&6C-Rank: Diamond Authority'
  Description:
  - '&7Mine &e48 Diamond Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: DIAMOND
  Type: MINE_BLOCK
  Target: DIAMOND_ORE
  Amount: 48
  Quest-Line: c_rank_delving
  Line-Order: 2
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2250
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 2800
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
