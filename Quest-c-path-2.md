# C-Rank: Angler Survey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_path_2`

## Objective

- Catch 90 fish.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Angler Survey |
| Icon | FISHING_ROD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 90 |
| Quest-Line | c_rank_pathfinder |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2000 |
| Skill-XP | Enabled: True; FISHING: 2500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-pathfinder)

## Full configuration record

```yaml
c_path_2:
  Display-Name: '&6C-Rank: Angler Survey'
  Description:
  - '&7Catch &e90 fish&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: FISHING_ROD
  Type: CATCH_FISH
  Target: ANY
  Amount: 90
  Quest-Line: c_rank_pathfinder
  Line-Order: 2
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2000
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 2500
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
