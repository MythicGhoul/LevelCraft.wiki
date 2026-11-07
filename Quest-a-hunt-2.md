# A-Rank: Monument Breaker — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_hunt_2`

## Objective

- Defeat 6 Elder Guardian.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Monument Breaker |
| Icon | PRISMARINE_CRYSTALS |
| Type | KILL_MOB |
| Target | ELDER_GUARDIAN |
| Amount | 6 |
| Quest-Line | a_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 6250 |
| Skill-XP | Enabled: True; COMBAT: 7200 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-hunts)

## Full configuration record

```yaml
a_hunt_2:
  Display-Name: '&cA-Rank: Monument Breaker'
  Description:
  - '&7Defeat &e6 Elder Guardian&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: PRISMARINE_CRYSTALS
  Type: KILL_MOB
  Target: ELDER_GUARDIAN
  Amount: 6
  Quest-Line: a_rank_hunts
  Line-Order: 2
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 6250
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 7200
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
