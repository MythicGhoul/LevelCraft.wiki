# A-Rank: Royal Excavation — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_delve_3`

## Objective

- Excavate 2048 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Royal Excavation |
| Icon | NETHERITE_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 2048 |
| Quest-Line | a_rank_delving |
| Line-Order | 3 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 7200 |
| Skill-XP | Enabled: True; EXCAVATION: 9000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-delving)

## Full configuration record

```yaml
a_delve_3:
  Display-Name: '&cA-Rank: Royal Excavation'
  Description:
  - '&7Excavate &e2048 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHERITE_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 2048
  Quest-Line: a_rank_delving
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
        EXCAVATION: 9000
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
