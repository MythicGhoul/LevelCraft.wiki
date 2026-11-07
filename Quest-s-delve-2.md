# S-Rank: Obsidian Dominion — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_delve_2`

## Objective

- Mine 512 Obsidian.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Obsidian Dominion |
| Icon | OBSIDIAN |
| Type | MINE_BLOCK |
| Target | OBSIDIAN |
| Amount | 512 |
| Quest-Line | s_rank_delving |
| Line-Order | 2 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 11200 |
| Skill-XP | Enabled: True; MINING: 14000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-delving)

## Full configuration record

```yaml
s_delve_2:
  Display-Name: '&4&lS-Rank: Obsidian Dominion'
  Description:
  - '&7Mine &e512 Obsidian&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: OBSIDIAN
  Type: MINE_BLOCK
  Target: OBSIDIAN
  Amount: 512
  Quest-Line: s_rank_delving
  Line-Order: 2
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 11200
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 14000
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
