# E-Rank: Flame Discipline — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_standing_3`

## Objective

- Cast 20 Flame spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Flame Discipline |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | FLAME |
| Amount | 20 |
| Quest-Line | e_rank_standing |
| Line-Order | 3 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 900 |
| Skill-XP | Enabled: True; SORCERY: 1080 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-standing)

## Full configuration record

```yaml
e_standing_3:
  Display-Name: '&bE-Rank: Flame Discipline'
  Description:
  - '&7Cast &e20 Flame spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: FLAME
  Amount: 20
  Quest-Line: e_rank_standing
  Line-Order: 3
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 900
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 1080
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
