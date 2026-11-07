# C-Rank: Blazing Incursion — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_hunt_3`

## Objective

- Defeat 90 Blaze.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Blazing Incursion |
| Icon | BLAZE_ROD |
| Type | KILL_MOB |
| Target | BLAZE |
| Amount | 90 |
| Quest-Line | c_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2500 |
| Skill-XP | Enabled: True; COMBAT: 2800 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-hunts)

## Full configuration record

```yaml
c_hunt_3:
  Display-Name: '&6C-Rank: Blazing Incursion'
  Description:
  - '&7Defeat &e90 Blaze&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BLAZE_ROD
  Type: KILL_MOB
  Target: BLAZE
  Amount: 90
  Quest-Line: c_rank_hunts
  Line-Order: 3
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2500
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2800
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
