# B-Rank: Greater Flame Mastery — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_standing_3`

## Objective

- Cast 40 Greater Fire spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Greater Flame Mastery |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | GREATER_FIRE |
| Amount | 40 |
| Quest-Line | b_rank_standing |
| Line-Order | 3 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5050 |
| Skill-XP | Enabled: True; SORCERY: 6300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-standing)

## Full configuration record

```yaml
b_standing_3:
  Display-Name: '&9B-Rank: Greater Flame Mastery'
  Description:
  - '&7Cast &e40 Greater Fire spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: GREATER_FIRE
  Amount: 40
  Quest-Line: b_rank_standing
  Line-Order: 3
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5050
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 6300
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
