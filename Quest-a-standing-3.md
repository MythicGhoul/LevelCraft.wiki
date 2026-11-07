# A-Rank: Tempest Mastery — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_standing_3`

## Objective

- Cast 55 Greater Lightning spells.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Tempest Mastery |
| Icon | ENCHANTED_BOOK |
| Type | CAST_SPELL |
| Target | GREATER_LIGHTNING |
| Amount | 55 |
| Quest-Line | a_rank_standing |
| Line-Order | 3 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8650 |
| Skill-XP | Enabled: True; SORCERY: 10800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-standing)

## Full configuration record

```yaml
a_standing_3:
  Display-Name: '&cA-Rank: Tempest Mastery'
  Description:
  - '&7Cast &e55 Greater Lightning spells&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_BOOK
  Type: CAST_SPELL
  Target: GREATER_LIGHTNING
  Amount: 55
  Quest-Line: a_rank_standing
  Line-Order: 3
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8650
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 10800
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
