# D-Rank: Frontier Excavation — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_delve_3`

## Objective

- Excavate 512 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Frontier Excavation |
| Icon | DIAMOND_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 512 |
| Quest-Line | d_rank_delving |
| Line-Order | 3 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1350 |
| Skill-XP | Enabled: True; EXCAVATION: 1650 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-delving)

## Full configuration record

```yaml
d_delve_3:
  Display-Name: '&fD-Rank: Frontier Excavation'
  Description:
  - '&7Excavate &e512 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: DIAMOND_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 512
  Quest-Line: d_rank_delving
  Line-Order: 3
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1350
    Skill-XP:
      Enabled: true
      Rewards:
        EXCAVATION: 1650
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
