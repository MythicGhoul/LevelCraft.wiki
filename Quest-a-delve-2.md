# A-Rank: Emerald Sovereignty — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_delve_2`

## Objective

- Mine 64 Emerald Ore.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Emerald Sovereignty |
| Icon | EMERALD_BLOCK |
| Type | MINE_BLOCK |
| Target | EMERALD_ORE |
| Amount | 64 |
| Quest-Line | a_rank_delving |
| Line-Order | 2 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 6700 |
| Skill-XP | Enabled: True; MINING: 8400 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-delving)

## Full configuration record

```yaml
a_delve_2:
  Display-Name: '&cA-Rank: Emerald Sovereignty'
  Description:
  - '&7Mine &e64 Emerald Ore&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: EMERALD_BLOCK
  Type: MINE_BLOCK
  Target: EMERALD_ORE
  Amount: 64
  Quest-Line: a_rank_delving
  Line-Order: 2
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 6700
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 8400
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
