# C-Rank: Temple Watch — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_hunt_4`

## Objective

- Defeat 75 Guardian.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Temple Watch |
| Icon | PRISMARINE_SHARD |
| Type | KILL_MOB |
| Target | GUARDIAN |
| Amount | 75 |
| Quest-Line | c_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2900 |
| Skill-XP | Enabled: True; COMBAT: 3200 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-hunts)

## Full configuration record

```yaml
c_hunt_4:
  Display-Name: '&6C-Rank: Temple Watch'
  Description:
  - '&7Defeat &e75 Guardian&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: PRISMARINE_SHARD
  Type: KILL_MOB
  Target: GUARDIAN
  Amount: 75
  Quest-Line: c_rank_hunts
  Line-Order: 4
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2900
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 3200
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
