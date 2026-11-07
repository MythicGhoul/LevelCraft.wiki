# B-Rank: Level 5 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_delve_4`

## Objective

- Eliminate 1 level 5 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Level 5 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_5 |
| Amount | 1 |
| Quest-Line | b_rank_delving |
| Line-Order | 4 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5600 |
| Skill-XP | Enabled: True; COMBAT: 4200, EXPLORATION: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-delving)

## Full configuration record

```yaml
b_delve_4:
  Display-Name: '&9B-Rank: Level 5 Core Purge'
  Description:
  - '&7Eliminate &e1 level 5 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_5
  Amount: 1
  Quest-Line: b_rank_delving
  Line-Order: 4
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5600
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 4200
        EXPLORATION: 3500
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
