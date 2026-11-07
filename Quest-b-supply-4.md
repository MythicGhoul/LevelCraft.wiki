# B-Rank: Anchor Reserve — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_supply_4`

## Objective

- Complete the Guild order for 4 Respawn Anchor.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Anchor Reserve |
| Icon | RESPAWN_ANCHOR |
| Type | CRAFT_ITEM |
| Target | RESPAWN_ANCHOR |
| Amount | 4 |
| Quest-Line | b_rank_supply |
| Line-Order | 4 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5050 |
| Skill-XP | Enabled: True; SMITHING: 6300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-supply)

## Full configuration record

```yaml
b_supply_4:
  Display-Name: '&9B-Rank: Anchor Reserve'
  Description:
  - '&7Complete the Guild order for &e4 Respawn Anchor&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CRAFT_ITEM
  Target: RESPAWN_ANCHOR
  Amount: 4
  Quest-Line: b_rank_supply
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
        SMITHING: 6300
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
