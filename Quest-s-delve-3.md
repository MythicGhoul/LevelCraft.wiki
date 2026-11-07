# S-Rank: Worldshaper Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_delve_3`

## Objective

- Excavate 4096 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Worldshaper Contract |
| Icon | NETHERITE_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 4096 |
| Quest-Line | s_rank_delving |
| Line-Order | 3 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 12000 |
| Skill-XP | Enabled: True; EXCAVATION: 15000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-delving)

## Full configuration record

```yaml
s_delve_3:
  Display-Name: '&4&lS-Rank: Worldshaper Contract'
  Description:
  - '&7Excavate &e4096 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHERITE_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 4096
  Quest-Line: s_rank_delving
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
        EXCAVATION: 15000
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
