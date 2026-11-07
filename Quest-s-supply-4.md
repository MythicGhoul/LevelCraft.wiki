# S-Rank: Beacon Constellation — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_supply_4`

## Objective

- Complete the Guild order for 8 Beacon.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Beacon Constellation |
| Icon | BEACON |
| Type | CRAFT_ITEM |
| Target | BEACON |
| Amount | 8 |
| Quest-Line | s_rank_supply |
| Line-Order | 4 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 14400 |
| Skill-XP | Enabled: True; SMITHING: 18000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-supply)

## Full configuration record

```yaml
s_supply_4:
  Display-Name: '&4&lS-Rank: Beacon Constellation'
  Description:
  - '&7Complete the Guild order for &e8 Beacon&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BEACON
  Type: CRAFT_ITEM
  Target: BEACON
  Amount: 8
  Quest-Line: s_rank_supply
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
        SMITHING: 18000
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
