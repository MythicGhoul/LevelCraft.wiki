# B-Rank: Soul Valley Works — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_delve_3`

## Objective

- Excavate 1024 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Soul Valley Works |
| Icon | SOUL_SAND |
| Type | DIG_BLOCK |
| Target | SOUL_SAND |
| Amount | 1024 |
| Quest-Line | b_rank_delving |
| Line-Order | 3 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4200 |
| Skill-XP | Enabled: True; EXCAVATION: 5250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-delving)

## Full configuration record

```yaml
b_delve_3:
  Display-Name: '&9B-Rank: Soul Valley Works'
  Description:
  - '&7Excavate &e1024 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SOUL_SAND
  Type: DIG_BLOCK
  Target: SOUL_SAND
  Amount: 1024
  Quest-Line: b_rank_delving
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
        EXCAVATION: 5250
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
