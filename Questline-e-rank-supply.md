# E-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `e_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 21 |
| Sequential | Yes |
| Permission-Tier | E |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [E-Rank: Timber for Shelter](Quest-e-supply-1) | CHOP_LOG | ANY | 128 |
| 2 | [E-Rank: Breadbasket Duty](Quest-e-supply-2) | HARVEST_CROP | WHEAT | 192 |
| 3 | [E-Rank: Guild Rations](Quest-e-supply-3) | CRAFT_ITEM | BREAD | 32 |
| 4 | [E-Rank: Militia Shields](Quest-e-supply-4) | CRAFT_ITEM | SHIELD | 2 |

## Exact questline configuration

```yaml
e_rank_supply:
  Display-Name: '&bE-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 21
  Sequential: true
  Permission-Tier: E
  Quests:
  - e_supply_1
  - e_supply_2
  - e_supply_3
  - e_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
