# S-Rank: Absolute Frost Mastery — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_standing_3`

## Objective

- Cast 80 Greater Ice spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Absolute Frost Mastery |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | GREATER_ICE |
| Amount | 80 |
| Quest-Line | s_rank_standing |
| Line-Order | 3 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 14400 |
| Skill-XP | Enabled: True; SORCERY: 18000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-standing)

## Full configuration record

```yaml
s_standing_3:
  Display-Name: '&4&lS-Rank: Absolute Frost Mastery'
  Description:
  - '&7Cast &e80 Greater Ice spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: GREATER_ICE
  Amount: 80
  Quest-Line: s_rank_standing
  Line-Order: 3
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 14400
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 18000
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
