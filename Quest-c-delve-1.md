# C-Rank: Redstone Mandate — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_delve_1`

## Objective

- Mine 256 Redstone Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Redstone Mandate |
| Icon | REDSTONE |
| Type | MINE_BLOCK |
| Target | REDSTONE_ORE |
| Amount | 256 |
| Quest-Line | c_rank_delving |
| Line-Order | 1 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1850 |
| Skill-XP | Enabled: True; MINING: 2300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-delving)

## Full configuration record

```yaml
c_delve_1:
  Display-Name: '&6C-Rank: Redstone Mandate'
  Description:
  - '&7Mine &e256 Redstone Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: REDSTONE
  Type: MINE_BLOCK
  Target: REDSTONE_ORE
  Amount: 256
  Quest-Line: c_rank_delving
  Line-Order: 1
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1850
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 2300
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
