# B-Rank: Fortress Cull — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_hunt_1`

## Objective

- Defeat 120 Wither Skeleton.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Fortress Cull |
| Icon | WITHER_SKELETON_SKULL |
| Type | KILL_MOB |
| Target | WITHER_SKELETON |
| Amount | 120 |
| Quest-Line | b_rank_hunts |
| Line-Order | 1 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2950 |
| Skill-XP | Enabled: True; COMBAT: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-hunts)

## Full configuration record

```yaml
b_hunt_1:
  Display-Name: '&9B-Rank: Fortress Cull'
  Description:
  - '&7Defeat &e120 Wither Skeleton&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: WITHER_SKELETON_SKULL
  Type: KILL_MOB
  Target: WITHER_SKELETON
  Amount: 120
  Quest-Line: b_rank_hunts
  Line-Order: 1
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2950
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 3500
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
