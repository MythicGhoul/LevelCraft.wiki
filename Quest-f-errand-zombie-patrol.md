# F-Rank: Zombie Patrol — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_zombie_patrol`

## Objective

- Clear out 12 zombies near the settlements.
- A simple repeatable Guild contract.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Zombie Patrol |
| Icon | ROTTEN_FLESH |
| Type | KILL_MOB |
| Target | ZOMBIE |
| Amount | 12 |
| Quest-Line | f_rank_errands |
| Line-Order | 1 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 75 |
| Skill-XP | Enabled: True; COMBAT: 100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_zombie_patrol:
  Display-Name: '&7F-Rank: Zombie Patrol'
  Description:
  - '&7Clear out &a12 zombies &7near the settlements.'
  - '&8A simple repeatable Guild contract.'
  Icon: ROTTEN_FLESH
  Type: KILL_MOB
  Target: ZOMBIE
  Amount: 12
  Quest-Line: f_rank_errands
  Line-Order: 1
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 75
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 100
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
