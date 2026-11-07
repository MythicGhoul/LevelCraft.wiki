# S-Rank: Nether Legion — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_hunt_1`

## Objective

- Defeat 300 Wither Skeleton.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Nether Legion |
| Icon | WITHER_SKELETON_SKULL |
| Type | KILL_MOB |
| Target | WITHER_SKELETON |
| Amount | 300 |
| Quest-Line | s_rank_hunts |
| Line-Order | 1 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8400 |
| Skill-XP | Enabled: True; COMBAT: 10000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-hunts)

## Full configuration record

```yaml
s_hunt_1:
  Display-Name: '&4&lS-Rank: Nether Legion'
  Description:
  - '&7Defeat &e300 Wither Skeleton&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: WITHER_SKELETON_SKULL
  Type: KILL_MOB
  Target: WITHER_SKELETON
  Amount: 300
  Quest-Line: s_rank_hunts
  Line-Order: 1
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8400
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 10000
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
