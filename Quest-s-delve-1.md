# S-Rank: Mythic Netherite Reserve — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_delve_1`

## Objective

- Mine 128 Ancient Debris.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Mythic Netherite Reserve |
| Icon | NETHERITE_BLOCK |
| Type | MINE_BLOCK |
| Target | ANCIENT_DEBRIS |
| Amount | 128 |
| Quest-Line | s_rank_delving |
| Line-Order | 1 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 9200 |
| Skill-XP | Enabled: True; MINING: 11500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-delving)

## Full configuration record

```yaml
s_delve_1:
  Display-Name: '&4&lS-Rank: Mythic Netherite Reserve'
  Description:
  - '&7Mine &e128 Ancient Debris&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHERITE_BLOCK
  Type: MINE_BLOCK
  Target: ANCIENT_DEBRIS
  Amount: 128
  Quest-Line: s_rank_delving
  Line-Order: 1
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 9200
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 11500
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
