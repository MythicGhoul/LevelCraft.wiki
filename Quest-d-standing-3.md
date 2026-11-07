# D-Rank: Storm Discipline — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_standing_3`

## Objective

- Cast 30 Lightning spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Storm Discipline |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | LIGHTNING |
| Amount | 30 |
| Quest-Line | d_rank_standing |
| Line-Order | 3 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1600 |
| Skill-XP | Enabled: True; SORCERY: 1980 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-standing)

## Full configuration record

```yaml
d_standing_3:
  Display-Name: '&fD-Rank: Storm Discipline'
  Description:
  - '&7Cast &e30 Lightning spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: LIGHTNING
  Amount: 30
  Quest-Line: d_rank_standing
  Line-Order: 3
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1600
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 1980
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
