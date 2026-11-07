# E-Rank: Coal Commission — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_delve_1`

## Objective

- Mine 96 Coal Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Coal Commission |
| Icon | COAL |
| Type | MINE_BLOCK |
| Target | COAL_ORE |
| Amount | 96 |
| Quest-Line | e_rank_delving |
| Line-Order | 1 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 600 |
| Skill-XP | Enabled: True; MINING: 690 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-delving)

## Full configuration record

```yaml
e_delve_1:
  Display-Name: '&bE-Rank: Coal Commission'
  Description:
  - '&7Mine &e96 Coal Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: COAL
  Type: MINE_BLOCK
  Target: COAL_ORE
  Amount: 96
  Quest-Line: e_rank_delving
  Line-Order: 1
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 600
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 690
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
