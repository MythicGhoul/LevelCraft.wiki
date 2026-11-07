# D-Rank: Sunken Patrol — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_hunt_2`

## Objective

- Defeat 65 Drowned.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Sunken Patrol |
| Icon | TRIDENT |
| Type | KILL_MOB |
| Target | DROWNED |
| Amount | 65 |
| Quest-Line | d_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1150 |
| Skill-XP | Enabled: True; COMBAT: 1320 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-hunts)

## Full configuration record

```yaml
d_hunt_2:
  Display-Name: '&fD-Rank: Sunken Patrol'
  Description:
  - '&7Defeat &e65 Drowned&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: TRIDENT
  Type: KILL_MOB
  Target: DROWNED
  Amount: 65
  Quest-Line: d_rank_hunts
  Line-Order: 2
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1150
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1320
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
