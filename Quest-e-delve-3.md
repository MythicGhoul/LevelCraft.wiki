# E-Rank: Roadwork Detail — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_delve_3`

## Objective

- Excavate 256 approved blocks.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Roadwork Detail |
| Icon | IRON_SHOVEL |
| Type | DIG_BLOCK |
| Target | ANY |
| Amount | 256 |
| Quest-Line | e_rank_delving |
| Line-Order | 3 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 750 |
| Skill-XP | Enabled: True; EXCAVATION: 900 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-delving)

## Full configuration record

```yaml
e_delve_3:
  Display-Name: '&bE-Rank: Roadwork Detail'
  Description:
  - '&7Excavate &e256 approved blocks&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: IRON_SHOVEL
  Type: DIG_BLOCK
  Target: ANY
  Amount: 256
  Quest-Line: e_rank_delving
  Line-Order: 3
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 750
    Skill-XP:
      Enabled: true
      Rewards:
        EXCAVATION: 900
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
