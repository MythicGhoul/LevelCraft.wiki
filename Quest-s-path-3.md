# S-Rank: Arcane Fieldwork — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_path_3`

## Objective

- Cast 275 spells of any type.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Arcane Fieldwork |
| Icon | BLAZE_ROD |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 275 |
| Quest-Line | s_rank_pathfinder |
| Line-Order | 3 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 12000 |
| Skill-XP | Enabled: True; SORCERY: 15000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-pathfinder)

## Full configuration record

```yaml
s_path_3:
  Display-Name: '&4&lS-Rank: Arcane Fieldwork'
  Description:
  - '&7Cast &e275 spells&7 of any type.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: CAST_SPELL
  Target: ANY
  Amount: 275
  Quest-Line: s_rank_pathfinder
  Line-Order: 3
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 12000
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 15000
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
