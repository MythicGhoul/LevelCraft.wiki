# Prestige, Ascension and Perk Tree

*[Progression](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml / src/PrestigeSystem/PrestigeManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Prestige is a repeatable progression loop with server-configurable requirements and reset behavior. Its source is `PrestigeManager.java`, with UI in `PrestigeGUI.java` and per-perk enumeration in `PrestigePerk.java`.

## Exact `config.yml` defaults

| Configuration key | Shipped default |
| --- | --- |
| Max-Level | 5 |
| XP-Boost-Per-Level | 0.1 |
| Requirement.Mode | HIGHEST_SKILLS |
| Requirement.Highest-Skills-Count | 7 |
| Requirement.Required-Score | 300 |
| Requirement.Required-Score-Increase-Per-Prestige | 25 |
| Requirement.Excluded-Skills | List of 1 items: FISHING |
| Reset.Mode | ELIGIBLE_SKILLS |
| Ascension.Require-Race-And-Path | Yes |
| Ascension.Points-Per-Level | 3 |
| Ascension.Bonus-Points-At-Max | 0 |
| Ascension.Titles.0 | Mortal |
| Ascension.Titles.1 | Awakened |
| Ascension.Titles.2 | Transcendent |
| Ascension.Titles.3 | Exalted |
| Ascension.Titles.4 | Mythic |
| Ascension.Titles.5 | Ascendant |
| Ascension.Requirements.1.Rank | C |
| Ascension.Requirements.1.Prestige-Score | 300 |
| Ascension.Requirements.1.Completed-Quests | 10 |
| Ascension.Requirements.1.Bosses-Defeated | 1 |
| Ascension.Requirements.1.Corruption-Cores-Cleansed | 1 |
| Ascension.Requirements.1.Shrines-Discovered | 1 |
| Ascension.Requirements.1.Money | 25000 |
| Ascension.Requirements.2.Rank | B |
| Ascension.Requirements.2.Prestige-Score | 315 |
| Ascension.Requirements.2.Completed-Quests | 20 |
| Ascension.Requirements.2.Bosses-Defeated | 3 |
| Ascension.Requirements.2.Corruption-Cores-Cleansed | 2 |
| Ascension.Requirements.2.Shrines-Discovered | 2 |
| Ascension.Requirements.2.Money | 50000 |
| Ascension.Requirements.3.Rank | A |
| Ascension.Requirements.3.Prestige-Score | 325 |
| Ascension.Requirements.3.Completed-Quests | 30 |
| Ascension.Requirements.3.Bosses-Defeated | 6 |
| Ascension.Requirements.3.Corruption-Cores-Cleansed | 4 |
| Ascension.Requirements.3.Shrines-Discovered | 3 |
| Ascension.Requirements.3.Money | 100000 |
| Ascension.Requirements.4.Rank | S |
| Ascension.Requirements.4.Prestige-Score | 335 |
| Ascension.Requirements.4.Completed-Quests | 40 |
| Ascension.Requirements.4.Bosses-Defeated | 10 |
| Ascension.Requirements.4.Corruption-Cores-Cleansed | 6 |
| Ascension.Requirements.4.Shrines-Discovered | 4 |
| Ascension.Requirements.4.Money | 175000 |
| Ascension.Requirements.5.Rank | S |
| Ascension.Requirements.5.Prestige-Score | 345 |
| Ascension.Requirements.5.Completed-Quests | 50 |
| Ascension.Requirements.5.Bosses-Defeated | 15 |
| Ascension.Requirements.5.Corruption-Cores-Cleansed | 10 |
| Ascension.Requirements.5.Shrines-Discovered | 5 |
| Ascension.Requirements.5.Money | 250000 |
| Ascension.Rewards.1.Commands | List of 0 items: None |
| Ascension.Rewards.2.Commands | List of 0 items: None |
| Ascension.Rewards.3.Commands | List of 0 items: None |
| Ascension.Rewards.4.Commands | List of 0 items: None |
| Ascension.Rewards.5.Commands | List of 0 items: None |
| Perks.POWER.Max-Level | 5 |
| Perks.POWER.Damage-Percent-Per-Level | 2.0 |
| Perks.SURVIVAL.Max-Level | 5 |
| Perks.SURVIVAL.Health-Per-Level | 10.0 |
| Perks.SURVIVAL.Corruption-Resistance-Per-Level | 0.03 |
| Perks.ARCANE.Max-Level | 5 |
| Perks.ARCANE.Mana-Per-Level | 10 |
| Perks.ARCANE.Mana-Regen-Per-Level | 1 |
| Perks.FORTUNE.Max-Level | 5 |
| Perks.FORTUNE.Coin-Bonus-Per-Level | 0.03 |
| Perks.FORTUNE.Guild-Loot-Chance-Per-Level | 0.05 |
| Perks.MASTERY.Max-Level | 5 |
| Perks.MASTERY.XP-Bonus-Per-Level | 0.03 |
| Perks.SOUL.Max-Level | 5 |
| Perks.SOUL.Souls-Per-Level | 1 |

## Ascending

`performAscension` verifies requirements and cost, withdraws configured money through Vault if needed, resets the configured skills, increments Prestige, replenishes souls to their new maximum, awards Ascension Points and runs configured console commands. It then publishes `LevelCraftPrestigeEvent`.

Prestige titles are configurable; fallback names in Java are: Prestige 0 **Mortal**, 1 **Awakened**, 2 **Transcendent**, 3 **Exalted**, 4 **Mythic**, 5 **Ascendant**.

## XP and skill points

XP boost and point awarding are separate. Code uses `Prestige.XP-Boost-Per-Level` as a starting configuration value and supports progression rewards for Power, Survival, Arcane, Fortune, Mastery and Soul perks. The detailed costs and caps are in the table above.

[Skill cap and XP](Progression-and-XP) · [Souls](Coin-Economy-and-Souls)

---

[← Wiki home](Home) · [All pages](All-Pages)
