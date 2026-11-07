# A Is For Absolutely Not! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `arank_boss`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | A Is For Absolutely Not! |
| Type | KILL_BOSS |
| Target | A_RANK_PROMO |
| Amount | 1 |
| Quest-Line | arank |
| Line-Order | 11 |
| Permission-Tier | B |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 7500 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing your exam! You are now A-Rank, manuadd %player% a-rank, crate key givem %player% artifact 4, bcast Congratulations %player%, for reaching A-Rank., manudelp %player% essentials.warps.Boss-A-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-arank)

## Full configuration record

```yaml
arank_boss:
  Display-Name: '&d&lA Is For Absolutely Not!'
  Type: KILL_BOSS
  Target: A_RANK_PROMO
  Amount: 1
  Quest-Line: arank
  Line-Order: 11
  Permission-Tier: B
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 7500
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing your exam! You are now &dA-Rank
      - manuadd %player% a-rank
      - crate key givem %player% artifact 4
      - bcast Congratulations %player%, for reaching A-Rank.
      - manudelp %player% essentials.warps.Boss-A-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
