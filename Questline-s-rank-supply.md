# S-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `s_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 30 |
| Sequential | Yes |
| Permission-Tier | S |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [S-Rank: Worldtree Timber](Quest-s-supply-1) | CHOP_LOG | ANY | 1500 |
| 2 | [S-Rank: Legendary Harvest](Quest-s-supply-2) | HARVEST_CROP | NETHER_WART | 1200 |
| 3 | [S-Rank: Heroic Provisions](Quest-s-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 64 |
| 4 | [S-Rank: Beacon Constellation](Quest-s-supply-4) | CRAFT_ITEM | BEACON | 8 |

## Exact questline configuration

```yaml
s_rank_supply:
  Display-Name: '&4&lS-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 30
  Sequential: true
  Permission-Tier: S
  Quests:
  - s_supply_1
  - s_supply_2
  - s_supply_3
  - s_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
