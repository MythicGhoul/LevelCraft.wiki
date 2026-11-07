# E-Rank: First Iron Order — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_delve_2`

## Objective

- Mine 64 Iron Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: First Iron Order |
| Icon | IRON_INGOT |
| Type | MINE_BLOCK |
| Target | IRON_ORE |
| Amount | 64 |
| Quest-Line | e_rank_delving |
| Line-Order | 2 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 700 |
| Skill-XP | Enabled: True; MINING: 840 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-delving)

## Full configuration record

```yaml
e_delve_2:
  Display-Name: '&bE-Rank: First Iron Order'
  Description:
  - '&7Mine &e64 Iron Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: IRON_INGOT
  Type: MINE_BLOCK
  Target: IRON_ORE
  Amount: 64
  Quest-Line: e_rank_delving
  Line-Order: 2
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 700
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 840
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
