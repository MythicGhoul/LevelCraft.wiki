# S-Rank: Silence the Deep — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_hunt_3`

## Objective

- Defeat 6 Warden.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Silence the Deep |
| Icon | ECHO_SHARD |
| Type | KILL_MOB |
| Target | WARDEN |
| Amount | 6 |
| Quest-Line | s_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 12400 |
| Skill-XP | Enabled: True; COMBAT: 14000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-hunts)

## Full configuration record

```yaml
s_hunt_3:
  Display-Name: '&4&lS-Rank: Silence the Deep'
  Description:
  - '&7Defeat &e6 Warden&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ECHO_SHARD
  Type: KILL_MOB
  Target: WARDEN
  Amount: 6
  Quest-Line: s_rank_hunts
  Line-Order: 3
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 12400
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 14000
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
