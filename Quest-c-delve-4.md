# C-Rank: Level 3 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_delve_4`

## Objective

- Eliminate 1 level 3 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Level 3 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_3 |
| Amount | 1 |
| Quest-Line | c_rank_delving |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3200 |
| Skill-XP | Enabled: True; COMBAT: 2400, EXPLORATION: 2000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-delving)

## Full configuration record

```yaml
c_delve_4:
  Display-Name: '&6C-Rank: Level 3 Core Purge'
  Description:
  - '&7Eliminate &e1 level 3 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_3
  Amount: 1
  Quest-Line: c_rank_delving
  Line-Order: 4
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3200
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2400
        EXPLORATION: 2000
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
