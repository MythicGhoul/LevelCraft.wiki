# D-Rank: Angler Survey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_path_2`

## Objective

- Catch 55 fish.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Angler Survey |
| Icon | FISHING_ROD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 55 |
| Quest-Line | d_rank_pathfinder |
| Line-Order | 2 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1100 |
| Skill-XP | Enabled: True; FISHING: 1375 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-pathfinder)

## Full configuration record

```yaml
d_path_2:
  Display-Name: '&fD-Rank: Angler Survey'
  Description:
  - '&7Catch &e55 fish&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: FISHING_ROD
  Type: CATCH_FISH
  Target: ANY
  Amount: 55
  Quest-Line: d_rank_pathfinder
  Line-Order: 2
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1100
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 1375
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
