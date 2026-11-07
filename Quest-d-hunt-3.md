# D-Rank: Night Eyes — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_hunt_3`

## Objective

- Defeat 50 Enderman.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Night Eyes |
| Icon | ENDER_PEARL |
| Type | KILL_MOB |
| Target | ENDERMAN |
| Amount | 50 |
| Quest-Line | d_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1400 |
| Skill-XP | Enabled: True; COMBAT: 1540 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-hunts)

## Full configuration record

```yaml
d_hunt_3:
  Display-Name: '&fD-Rank: Night Eyes'
  Description:
  - '&7Defeat &e50 Enderman&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENDER_PEARL
  Type: KILL_MOB
  Target: ENDERMAN
  Amount: 50
  Quest-Line: d_rank_hunts
  Line-Order: 3
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1400
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1540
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
