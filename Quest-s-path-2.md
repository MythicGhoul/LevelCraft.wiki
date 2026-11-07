# S-Rank: Angler Survey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_path_2`

## Objective

- Catch 350 fish.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Angler Survey |
| Icon | FISHING_ROD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 350 |
| Quest-Line | s_rank_pathfinder |
| Line-Order | 2 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 10000 |
| Skill-XP | Enabled: True; FISHING: 12500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-pathfinder)

## Full configuration record

```yaml
s_path_2:
  Display-Name: '&4&lS-Rank: Angler Survey'
  Description:
  - '&7Catch &e350 fish&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: FISHING_ROD
  Type: CATCH_FISH
  Target: ANY
  Amount: 350
  Quest-Line: s_rank_pathfinder
  Line-Order: 2
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 10000
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 12500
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
