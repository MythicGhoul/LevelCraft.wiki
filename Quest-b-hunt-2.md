# B-Rank: Bastion Breach — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_hunt_2`

## Objective

- Defeat 45 Piglin Brute.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Bastion Breach |
| Icon | GOLDEN_AXE |
| Type | KILL_MOB |
| Target | PIGLIN_BRUTE |
| Amount | 45 |
| Quest-Line | b_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3650 |
| Skill-XP | Enabled: True; COMBAT: 4200 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-hunts)

## Full configuration record

```yaml
b_hunt_2:
  Display-Name: '&9B-Rank: Bastion Breach'
  Description:
  - '&7Defeat &e45 Piglin Brute&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLDEN_AXE
  Type: KILL_MOB
  Target: PIGLIN_BRUTE
  Amount: 45
  Quest-Line: b_rank_hunts
  Line-Order: 2
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3650
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 4200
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
