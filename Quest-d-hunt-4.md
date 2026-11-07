# D-Rank: Coven Breaker — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_hunt_4`

## Objective

- Defeat 35 Witch.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Coven Breaker |
| Icon | POTION |
| Type | KILL_MOB |
| Target | WITCH |
| Amount | 35 |
| Quest-Line | d_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1600 |
| Skill-XP | Enabled: True; COMBAT: 1760 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-hunts)

## Full configuration record

```yaml
d_hunt_4:
  Display-Name: '&fD-Rank: Coven Breaker'
  Description:
  - '&7Defeat &e35 Witch&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: POTION
  Type: KILL_MOB
  Target: WITCH
  Amount: 35
  Quest-Line: d_rank_hunts
  Line-Order: 4
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1600
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1760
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
