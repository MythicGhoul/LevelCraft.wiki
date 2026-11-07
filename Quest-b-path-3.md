# B-Rank: Arcane Fieldwork — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_path_3`

## Objective

- Cast 115 spells of any type.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Arcane Fieldwork |
| Icon | BLAZE_ROD |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 115 |
| Quest-Line | b_rank_pathfinder |
| Line-Order | 3 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4200 |
| Skill-XP | Enabled: True; SORCERY: 5250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-pathfinder)

## Full configuration record

```yaml
b_path_3:
  Display-Name: '&9B-Rank: Arcane Fieldwork'
  Description:
  - '&7Cast &e115 spells&7 of any type.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: CAST_SPELL
  Target: ANY
  Amount: 115
  Quest-Line: b_rank_pathfinder
  Line-Order: 3
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 4200
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 5250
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
