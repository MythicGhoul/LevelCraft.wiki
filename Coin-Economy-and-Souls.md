# Coins, Vault Economy, Soul Items and Sacrifice

*[Economy](Home) · [All articles](All-Pages)*

> **Source of truth:** `SoulsManager.java / config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Economy

LevelCraft requires **Vault** and bridges configured coin rewards and NPC purchases through compatible Vault economy providers. Skill rewards, guild buyers, quest rewards and certain item effects may deposit or withdraw coins.

| Setting | Shipped default |
| --- | --- |
| Mob-Bag-Drops-Enabled | No |
| Action-Bar-Minimum | 100 |
| Multipliers.Combat-Level | 0.5 |
| Multipliers.Rank-Path-Bonus | Yes |
| Multipliers.Prestige-Bonus | 0.05 |
| Path-Bonuses.Warrior | 1.1 |
| Path-Bonuses.Artisan | 1.05 |
| Path-Bonuses.Ranger | 1.08 |
| Path-Bonuses.Scholar | 1.0 |
| Path-Bonuses.Nomad | 1.12 |
| Drops.Zombie | 10,20 |
| Drops.Spider | 5,15 |
| Drops.Skeleton | 20,30 |
| Drops.Creeper | 40,55 |
| Drops.Enderman | 12,16 |
| Drops.Witch | 35,50 |
| Drops.Silverfish | 15,25 |
| Drops.Blaze | 60,80 |
| Drops.Ghast | 75,100 |
| Drops.Husk | 12,35 |
| Drops.Drowned | 25,45 |
| Drops.Phantom | 70,90 |
| Drops.Stray | 30,50 |
| Drops.Vindicator | 45,65 |
| Drops.Evoker | 55,75 |
| Drops.Pillager | 40,60 |
| Drops.WitherSkeleton | 70,90 |
| Drops.Ravager | 80,100 |
| Drops.Illusioner | 90,110 |
| Drops.Shulker | 55,75 |
| Drops.ElderGuardian | 80,100 |
| Drops.Vex | 40,60 |
| Drops.PiglinBrute | 70,90 |
| Drops.Guardian | 40,60 |
| Drops.Hoglin | 30,50 |
| Drops.CaveSpider | 12,28 |
| Drops.Endermite | 18,30 |
| Drops.MagmaCube | 20,40 |
| Drops.Slime | 10,25 |
| Drops.Zoglin | 55,80 |
| Drops.ZombifiedPiglin | 28,48 |
| Drops.Bogged | 24,42 |
| Drops.Breeze | 65,90 |
| Drops.Creaking | 70,95 |
| Bosses.EnderDragon | 300,550 |
| Bosses.Wither | 500,750 |
| Bosses.Warden | 750,1000 |
| Animals | 3,10 |
| Rare-Drops.Enabled | Yes |
| Rare-Drops.Chances.Rare-Bag | 0.15 |
| Rare-Drops.Chances.Epic-Bag | 0.05 |
| Rare-Drops.Chances.Legendary-Bag | 0.01 |
| Rare-Drops.Values.Rare-Bag | 100,250 |
| Rare-Drops.Values.Epic-Bag | 250,500 |
| Rare-Drops.Values.Legendary-Bag | 500,1000 |

## Soul system

Souls are tracked by player and may be earned/consumed through deaths, rewards, prestige and Transmutation. Source files include `SoulSystem/SoulsManager.java`, `SoulType.java`, `SoulsDeathListener.java`.

| Setting | Shipped default |
| --- | --- |
| Starting | 5 |
| Maximum | 15 |
| Per-Prestige | 2 |
| Gain.Fragments.Enabled | Yes |
| Gain.Fragments.Drop-Chance | 0.02 |
| Gain.Fragments.Craft-Amount | 9 |
| Playtime-Rewards.Enabled | Yes |
| Playtime-Rewards.Hours-Per-Soul | 3 |
| Playtime-Rewards.Check-Interval-Seconds | 120 |
| Playtime-Rewards.Count-Spectators | No |
| Playtime-Rewards.Notify | Yes |
| Playtime-Rewards.Anti-AFK.Enabled | Yes |
| Playtime-Rewards.Anti-AFK.AFK-After-Minutes | 10 |
| Playtime-Rewards.Anti-AFK.Notify-When-AFK | No |
| Playtime-Rewards.Anti-AFK.Count-Movement-As-Activity | Yes |
| Playtime-Rewards.Anti-AFK.Ignore-Liquid-Movement | Yes |

## Commands

`/lc admin souls <player> <amount>`, `/lc admin soul <player> <amount>` and other source-defined admin subcommands can modify tracked resources. Use caution: syntax and permission coverage vary by handler.

[Transmutation](Transmutation-and-Aether) · [NPC shops](NPC-Shops-and-Guild-Buyers)

---

[← Wiki home](Home) · [All pages](All-Pages)
