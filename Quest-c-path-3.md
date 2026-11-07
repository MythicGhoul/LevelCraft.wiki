# C-Rank: Arcane Fieldwork — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_path_3`

## Objective

- Cast 75 spells of any type.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Arcane Fieldwork |
| Icon | BLAZE_ROD |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 75 |
| Quest-Line | c_rank_pathfinder |
| Line-Order | 3 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2400 |
| Skill-XP | Enabled: True; SORCERY: 3000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-pathfinder)

## Full configuration record

```yaml
c_path_3:
  Display-Name: '&6C-Rank: Arcane Fieldwork'
  Description:
  - '&7Cast &e75 spells&7 of any type.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: CAST_SPELL
  Target: ANY
  Amount: 75
  Quest-Line: c_rank_pathfinder
  Line-Order: 3
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2400
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 3000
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
