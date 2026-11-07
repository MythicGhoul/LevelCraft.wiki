# E-Rank: Arcane Fieldwork — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_path_3`

## Objective

- Cast 25 spells of any type.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Arcane Fieldwork |
| Icon | BLAZE_ROD |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 25 |
| Quest-Line | e_rank_pathfinder |
| Line-Order | 3 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 750 |
| Skill-XP | Enabled: True; SORCERY: 900 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-pathfinder)

## Full configuration record

```yaml
e_path_3:
  Display-Name: '&bE-Rank: Arcane Fieldwork'
  Description:
  - '&7Cast &e25 spells&7 of any type.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: CAST_SPELL
  Target: ANY
  Amount: 25
  Quest-Line: e_rank_pathfinder
  Line-Order: 3
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 750
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 900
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
