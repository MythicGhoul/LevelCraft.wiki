# S-Rank: Level 10 Core Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_delve_4`

## Objective

- Eliminate 1 level 10 corruption core.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Level 10 Core Purge |
| Icon | CRYING_OBSIDIAN |
| Type | CORRUPTION_CORE |
| Target | LEVEL_10 |
| Amount | 1 |
| Quest-Line | s_rank_delving |
| Line-Order | 4 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 16000 |
| Skill-XP | Enabled: True; COMBAT: 12000, EXPLORATION: 10000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-delving)

## Full configuration record

```yaml
s_delve_4:
  Display-Name: '&4&lS-Rank: Level 10 Core Purge'
  Description:
  - '&7Eliminate &e1 level 10 corruption core&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CRYING_OBSIDIAN
  Type: CORRUPTION_CORE
  Target: LEVEL_10
  Amount: 1
  Quest-Line: s_rank_delving
  Line-Order: 4
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 16000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 12000
        EXPLORATION: 10000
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
