# E-Rank: Level 1 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_delve_4`

## Objective

- Eliminate 1 level 1 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Level 1 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_1 |
| Amount | 1 |
| Quest-Line | e_rank_delving |
| Line-Order | 4 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1000 |
| Skill-XP | Enabled: True; COMBAT: 720, EXPLORATION: 600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-delving)

## Full configuration record

```yaml
e_delve_4:
  Display-Name: '&bE-Rank: Level 1 Core Purge'
  Description:
  - '&7Eliminate &e1 level 1 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_1
  Amount: 1
  Quest-Line: e_rank_delving
  Line-Order: 4
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 720
        EXPLORATION: 600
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
