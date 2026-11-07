# B-Rank: Ancient Fragments — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_delve_2`

## Objective

- Mine 32 Ancient Debris.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Ancient Fragments |
| Icon | ANCIENT_DEBRIS |
| Type | MINE_BLOCK |
| Target | ANCIENT_DEBRIS |
| Amount | 32 |
| Quest-Line | b_rank_delving |
| Line-Order | 2 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3900 |
| Skill-XP | Enabled: True; MINING: 4900 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-delving)

## Full configuration record

```yaml
b_delve_2:
  Display-Name: '&9B-Rank: Ancient Fragments'
  Description:
  - '&7Mine &e32 Ancient Debris&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ANCIENT_DEBRIS
  Type: MINE_BLOCK
  Target: ANCIENT_DEBRIS
  Amount: 32
  Quest-Line: b_rank_delving
  Line-Order: 2
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3900
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 4900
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
