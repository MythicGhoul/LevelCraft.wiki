# A-Rank: Level 7 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_delve_4`

## Objective

- Eliminate 1 level 7 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Level 7 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_7 |
| Amount | 1 |
| Quest-Line | a_rank_delving |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 9600 |
| Skill-XP | Enabled: True; COMBAT: 7200, EXPLORATION: 6000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-delving)

## Full configuration record

```yaml
a_delve_4:
  Display-Name: '&cA-Rank: Level 7 Core Purge'
  Description:
  - '&7Eliminate &e1 level 7 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_7
  Amount: 1
  Quest-Line: a_rank_delving
  Line-Order: 4
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 9600
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 7200
        EXPLORATION: 6000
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
