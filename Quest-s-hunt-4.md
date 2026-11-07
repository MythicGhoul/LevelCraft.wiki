# S-Rank: Wither Extinction — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_hunt_4`

## Objective

- Defeat 4 Wither.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Wither Extinction |
| Icon | NETHER_STAR |
| Type | KILL_MOB |
| Target | WITHER |
| Amount | 4 |
| Quest-Line | s_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 14400 |
| Skill-XP | Enabled: True; COMBAT: 16000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-hunts)

## Full configuration record

```yaml
s_hunt_4:
  Display-Name: '&4&lS-Rank: Wither Extinction'
  Description:
  - '&7Defeat &e4 Wither&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_MOB
  Target: WITHER
  Amount: 4
  Quest-Line: s_rank_hunts
  Line-Order: 4
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 14400
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 16000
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
