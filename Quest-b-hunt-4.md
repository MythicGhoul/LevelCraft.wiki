# B-Rank: Night-Sky Purge — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_hunt_4`

## Objective

- Defeat 100 Phantom.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Night-Sky Purge |
| Icon | PHANTOM_MEMBRANE |
| Type | KILL_MOB |
| Target | PHANTOM |
| Amount | 100 |
| Quest-Line | b_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5050 |
| Skill-XP | Enabled: True; COMBAT: 5600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-hunts)

## Full configuration record

```yaml
b_hunt_4:
  Display-Name: '&9B-Rank: Night-Sky Purge'
  Description:
  - '&7Defeat &e100 Phantom&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: PHANTOM_MEMBRANE
  Type: KILL_MOB
  Target: PHANTOM
  Amount: 100
  Quest-Line: b_rank_hunts
  Line-Order: 4
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5050
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 5600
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
