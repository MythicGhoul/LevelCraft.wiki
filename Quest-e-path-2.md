# E-Rank: Angler Survey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_path_2`

## Objective

- Catch 30 fish.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Angler Survey |
| Icon | FISHING_ROD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 30 |
| Quest-Line | e_rank_pathfinder |
| Line-Order | 2 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 600 |
| Skill-XP | Enabled: True; FISHING: 750 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-pathfinder)

## Full configuration record

```yaml
e_path_2:
  Display-Name: '&bE-Rank: Angler Survey'
  Description:
  - '&7Catch &e30 fish&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: FISHING_ROD
  Type: CATCH_FISH
  Target: ANY
  Amount: 30
  Quest-Line: e_rank_pathfinder
  Line-Order: 2
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 600
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 750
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
