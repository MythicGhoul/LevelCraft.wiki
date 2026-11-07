# D-Rank: Desert Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_hunt_1`

## Objective

- Defeat 80 Husk.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Desert Purge |
| Icon | SAND |
| Type | KILL_MOB |
| Target | HUSK |
| Amount | 80 |
| Quest-Line | d_rank_hunts |
| Line-Order | 1 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 950 |
| Skill-XP | Enabled: True; COMBAT: 1100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-hunts)

## Full configuration record

```yaml
d_hunt_1:
  Display-Name: '&fD-Rank: Desert Purge'
  Description:
  - '&7Defeat &e80 Husk&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SAND
  Type: KILL_MOB
  Target: HUSK
  Amount: 80
  Quest-Line: d_rank_hunts
  Line-Order: 1
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 950
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1100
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
