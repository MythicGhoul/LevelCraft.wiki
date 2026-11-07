# C-Rank: Guild Earthworks — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_delve_3`

## Objective

- Excavate 1024 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Guild Earthworks |
| Icon | DIAMOND_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 1024 |
| Quest-Line | c_rank_delving |
| Line-Order | 3 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2400 |
| Skill-XP | Enabled: True; EXCAVATION: 3000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-delving)

## Full configuration record

```yaml
c_delve_3:
  Display-Name: '&6C-Rank: Guild Earthworks'
  Description:
  - '&7Excavate &e1024 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: DIAMOND_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 1024
  Quest-Line: c_rank_delving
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
        EXCAVATION: 3000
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
