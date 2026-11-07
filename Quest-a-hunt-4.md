# A-Rank: Deep Dark Mandate — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_hunt_4`

## Objective

- Defeat 3 Warden.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Deep Dark Mandate |
| Icon | SCULK_CATALYST |
| Type | KILL_MOB |
| Target | WARDEN |
| Amount | 3 |
| Quest-Line | a_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8650 |
| Skill-XP | Enabled: True; COMBAT: 9600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-hunts)

## Full configuration record

```yaml
a_hunt_4:
  Display-Name: '&cA-Rank: Deep Dark Mandate'
  Description:
  - '&7Defeat &e3 Warden&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SCULK_CATALYST
  Type: KILL_MOB
  Target: WARDEN
  Amount: 3
  Quest-Line: a_rank_hunts
  Line-Order: 4
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8650
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 9600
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
