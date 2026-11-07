# A-Rank: Arcane Fieldwork — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_path_3`

## Objective

- Cast 175 spells of any type.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Arcane Fieldwork |
| Icon | BLAZE_ROD |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 175 |
| Quest-Line | a_rank_pathfinder |
| Line-Order | 3 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 7200 |
| Skill-XP | Enabled: True; SORCERY: 9000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-pathfinder)

## Full configuration record

```yaml
a_path_3:
  Display-Name: '&cA-Rank: Arcane Fieldwork'
  Description:
  - '&7Cast &e175 spells&7 of any type.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: CAST_SPELL
  Target: ANY
  Amount: 175
  Quest-Line: a_rank_pathfinder
  Line-Order: 3
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 7200
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 9000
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
