# Boss Ability Library

*[Bosses](Home) · [All articles](All-Pages)*

> **Source of truth:** `BossData/*Ability.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Bosses have individually configurable attacks with radius, damage, duration, chance and cooldown fields, controlled by separate `BossAbility` implementations. These classes are present in the supplied Java source:

| Ability | Java class |
| --- | --- |
| ArcaneBarrageAbility | src/BossData/ArcaneBarrageAbility.java |
| BerserkRageAbility | src/BossData/BerserkRageAbility.java |
| BonePrisonAbility | src/BossData/BonePrisonAbility.java |
| ChainLightningAbility | src/BossData/ChainLightningAbility.java |
| ChaosSwapAbility | src/BossData/ChaosSwapAbility.java |
| DeathBeamAbility | src/BossData/DeathBeamAbility.java |
| DoomMarkAbility | src/BossData/DoomMarkAbility.java |
| EarthSpikesAbility | src/BossData/EarthSpikesAbility.java |
| FireMagicAbility | src/BossData/FireMagicAbility.java |
| FlameWaveAbility | src/BossData/FlameWaveAbility.java |
| FrostNovaAbility | src/BossData/FrostNovaAbility.java |
| GravityWellAbility | src/BossData/GravityWellAbility.java |
| GroundSlamAbility | src/BossData/GroundSlamAbility.java |
| IceShardAbility | src/BossData/IceShardAbility.java |
| KnockbackAbility | src/BossData/KnockbackAbility.java |
| MeteorAbility | src/BossData/MeteorAbility.java |
| SeismicRingsAbility | src/BossData/SeismicRingsAbility.java |
| ShadowBoltAbility | src/BossData/ShadowBoltAbility.java |
| SoulDrainAbility | src/BossData/SoulDrainAbility.java |
| SummonMinionsAbility | src/BossData/SummonMinionsAbility.java |
| TeleportAbility | src/BossData/TeleportAbility.java |
| ThunderCageAbility | src/BossData/ThunderCageAbility.java |
| ToxicCloudAbility | src/BossData/ToxicCloudAbility.java |
| VoidStepAbility | src/BossData/VoidStepAbility.java |
| VoidTethersAbility | src/BossData/VoidTethersAbility.java |

Each [boss article](Bosses-Overview) shows the boss-specific configured ability parameters; different bosses can use the same ability with very different timing/damage.

[Boss compendium](Bosses-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
