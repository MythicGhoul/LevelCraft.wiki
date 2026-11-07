# A-Rank: Angler Survey — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_path_2`

## Objective

- Catch 220 fish.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Angler Survey |
| Icon | FISHING_ROD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 220 |
| Quest-Line | a_rank_pathfinder |
| Line-Order | 2 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 6000 |
| Skill-XP | Enabled: True; FISHING: 7500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-pathfinder)

## Full configuration record

```yaml
a_path_2:
  Display-Name: '&cA-Rank: Angler Survey'
  Description:
  - '&7Catch &e220 fish&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: FISHING_ROD
  Type: CATCH_FISH
  Target: ANY
  Amount: 220
  Quest-Line: a_rank_pathfinder
  Line-Order: 2
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 6000
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 7500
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
