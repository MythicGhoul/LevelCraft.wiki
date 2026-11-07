# S-Rank: Demon King Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_standing_4`

## Objective

- Defeat the world boss Demon King.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Demon King Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | DEMON_KING |
| Amount | 1 |
| Quest-Line | s_rank_standing |
| Line-Order | 4 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 20000 |
| Skill-XP | Enabled: True; COMBAT: 25000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-standing)

## Full configuration record

```yaml
s_standing_4:
  Display-Name: '&4&lS-Rank: Demon King Contract'
  Description:
  - '&7Defeat the world boss &eDemon King&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: DEMON_KING
  Amount: 1
  Quest-Line: s_rank_standing
  Line-Order: 4
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 20000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 25000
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
