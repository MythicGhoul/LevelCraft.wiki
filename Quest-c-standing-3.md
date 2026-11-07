# C-Rank: Frost Discipline — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_standing_3`

## Objective

- Cast 45 Ice spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Frost Discipline |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | ICE |
| Amount | 45 |
| Quest-Line | c_rank_standing |
| Line-Order | 3 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2900 |
| Skill-XP | Enabled: True; SORCERY: 3600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-standing)

## Full configuration record

```yaml
c_standing_3:
  Display-Name: '&6C-Rank: Frost Discipline'
  Description:
  - '&7Cast &e45 Ice spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: ICE
  Amount: 45
  Quest-Line: c_rank_standing
  Line-Order: 3
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2900
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 3600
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
