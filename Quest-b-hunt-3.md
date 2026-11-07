# B-Rank: End City Sweep — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_hunt_3`

## Objective

- Defeat 60 Shulker.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: End City Sweep |
| Icon | SHULKER_SHELL |
| Type | KILL_MOB |
| Target | SHULKER |
| Amount | 60 |
| Quest-Line | b_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4350 |
| Skill-XP | Enabled: True; COMBAT: 4900 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-hunts)

## Full configuration record

```yaml
b_hunt_3:
  Display-Name: '&9B-Rank: End City Sweep'
  Description:
  - '&7Defeat &e60 Shulker&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SHULKER_SHELL
  Type: KILL_MOB
  Target: SHULKER
  Amount: 60
  Quest-Line: b_rank_hunts
  Line-Order: 3
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 4350
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 4900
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
