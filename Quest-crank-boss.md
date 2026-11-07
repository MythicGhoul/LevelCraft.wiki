# C Is For Crap, I'm Screwed! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `crank_boss`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | C Is For Crap, I'm Screwed! |
| Type | KILL_BOSS |
| Target | C_RANK_PROMO |
| Amount | 1 |
| Quest-Line | crank |
| Line-Order | 11 |
| Permission-Tier | D |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 3500 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing your exam! You are now C-Rank, manuadd %player% c-rank, crate key givem %player% artifact 2, bcast Congratulations %player%, for reaching C-Rank., manudelp %player% essentials.warps.Boss-C-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-crank)

## Full configuration record

```yaml
crank_boss:
  Display-Name: '&b&lC Is For Crap, I''m Screwed!'
  Type: KILL_BOSS
  Target: C_RANK_PROMO
  Amount: 1
  Quest-Line: crank
  Line-Order: 11
  Permission-Tier: D
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 3500
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing your exam! You are now &bC-Rank
      - manuadd %player% c-rank
      - crate key givem %player% artifact 2
      - bcast Congratulations %player%, for reaching C-Rank.
      - manudelp %player% essentials.warps.Boss-C-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
