# D-Rank: Level 2 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_delve_4`

## Objective

- Eliminate 1 level 2 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Level 2 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_2 |
| Amount | 1 |
| Quest-Line | d_rank_delving |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1800 |
| Skill-XP | Enabled: True; COMBAT: 1320, EXPLORATION: 1100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-delving)

## Full configuration record

```yaml
d_delve_4:
  Display-Name: '&fD-Rank: Level 2 Core Purge'
  Description:
  - '&7Eliminate &e1 level 2 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_2
  Amount: 1
  Quest-Line: d_rank_delving
  Line-Order: 4
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1800
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1320
        EXPLORATION: 1100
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
