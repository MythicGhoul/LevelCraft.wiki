# Of "Cores" It's Corrupted — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `erank_core`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Of "Cores" It's Corrupted |
| Type | CORRUPTION_CORE |
| Target | CORRUPTION_CORE |
| Amount | 1 |
| Quest-Line | erank |
| Line-Order | 7 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 500, EXPLORATION: 500 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% You can now take on the E-Rank Promotion boss! use /warp Boss-E-Rank, manuaddp %player% essentials.warps.Boss-E-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-erank)

## Full configuration record

```yaml
erank_core:
  Display-Name: '&4&lOf "Cores" It''s Corrupted'
  Type: CORRUPTION_CORE
  Target: CORRUPTION_CORE
  Amount: 1
  Quest-Line: erank
  Line-Order: 7
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 500
        EXPLORATION: 500
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% You can now take on the E-Rank Promotion boss! use /warp Boss-E-Rank
      - manuaddp %player% essentials.warps.Boss-E-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
