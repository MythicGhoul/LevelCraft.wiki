# E-Rank: Gravebound Champion Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_standing_4`

## Objective

- Defeat the world boss Gravebound Champion.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Gravebound Champion Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | GRAVEBOUND_CHAMPION |
| Amount | 1 |
| Quest-Line | e_rank_standing |
| Line-Order | 4 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1250 |
| Skill-XP | Enabled: True; COMBAT: 1500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-standing)

## Full configuration record

```yaml
e_standing_4:
  Display-Name: '&bE-Rank: Gravebound Champion Contract'
  Description:
  - '&7Defeat the world boss &eGravebound Champion&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: GRAVEBOUND_CHAMPION
  Amount: 1
  Quest-Line: e_rank_standing
  Line-Order: 4
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1250
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1500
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
