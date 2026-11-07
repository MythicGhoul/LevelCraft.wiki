# A-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `a_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 21 |
| Sequential | Yes |
| Permission-Tier | A |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [A-Rank: Citadel Timber](Quest-a-supply-1) | CHOP_LOG | ANY | 960 |
| 2 | [A-Rank: Infernal Cultivation](Quest-a-supply-2) | HARVEST_CROP | NETHER_WART | 768 |
| 3 | [A-Rank: Champion Provisions](Quest-a-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 32 |
| 4 | [A-Rank: Guild Beacons](Quest-a-supply-4) | CRAFT_ITEM | BEACON | 4 |

## Exact questline configuration

```yaml
a_rank_supply:
  Display-Name: '&cA-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 21
  Sequential: true
  Permission-Tier: A
  Quests:
  - a_supply_1
  - a_supply_2
  - a_supply_3
  - a_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
