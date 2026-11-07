# A-Rank: Netherite Mandate — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_delve_1`

## Objective

- Mine 64 Ancient Debris.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Netherite Mandate |
| Icon | NETHERITE_SCRAP |
| Type | MINE_BLOCK |
| Target | ANCIENT_DEBRIS |
| Amount | 64 |
| Quest-Line | a_rank_delving |
| Line-Order | 1 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5500 |
| Skill-XP | Enabled: True; MINING: 6900 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-delving)

## Full configuration record

```yaml
a_delve_1:
  Display-Name: '&cA-Rank: Netherite Mandate'
  Description:
  - '&7Mine &e64 Ancient Debris&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHERITE_SCRAP
  Type: MINE_BLOCK
  Target: ANCIENT_DEBRIS
  Amount: 64
  Quest-Line: a_rank_delving
  Line-Order: 1
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5500
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 6900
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
