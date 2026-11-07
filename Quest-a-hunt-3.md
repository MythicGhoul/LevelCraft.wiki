# A-Rank: Siegebreaker — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_hunt_3`

## Objective

- Defeat 24 Ravager.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Siegebreaker |
| Icon | SADDLE |
| Type | KILL_MOB |
| Target | RAVAGER |
| Amount | 24 |
| Quest-Line | a_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 7450 |
| Skill-XP | Enabled: True; COMBAT: 8400 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-hunts)

## Full configuration record

```yaml
a_hunt_3:
  Display-Name: '&cA-Rank: Siegebreaker'
  Description:
  - '&7Defeat &e24 Ravager&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SADDLE
  Type: KILL_MOB
  Target: RAVAGER
  Amount: 24
  Quest-Line: a_rank_hunts
  Line-Order: 3
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 7450
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 8400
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
