# Complete Quest Catalogue — All 240

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The uploaded `quests.yml` defines **240 quests**; these pages preserve every objective, rank tier, configured reward, command reward and serialized YAML record.

Quest categories supported by the `QuestType` enum and manager include combat, boss kills, mining, logging, farming, crafting, spellcasting, travelling, trading, fishing and economy/event objectives. Exact supported enum values are in [Quest Types](Quest-Types).

## F-Rank quests (60)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [Woodcutting Skill](Quest-woodsman) | CHOP_LOG | OAK_LOG | 10 | [Line](Questline-starter) |
| [Miners Vision](Quest-mining) | MINE_BLOCK | COAL_ORE | 45 | [Line](Questline-starter) |
| [A New Journey](Quest-exploration) | WALK_DISTANCE | ANY | 300 | [Line](Questline-starter) |
| [Diggy Diggy Hole](Quest-diggyhole) | DIG_BLOCK | ANY | 40 | [Line](Questline-starter) |
| [Your First Rarity Item](Quest-craft) | CRAFT_ITEM | STONE_SWORD | 1 | [Line](Questline-starter) |
| [First Blood](Quest-first-blood) | KILL_MOB | ZOMBIE | 15 | [Line](Questline-starter) |
| [New Life](Quest-start-farm) | HARVEST_CROP | WHEAT | 10 | [Line](Questline-starter) |
| [Breaking Bread](Quest-breaking-bread) | CRAFT_ITEM | BREAD | 2 | [Line](Questline-starter) |
| [First Swing](Quest-log1) | CHOP_LOG | ANY | 10 | [Line](Questline-lumberjack) |
| [Splintered Beginnings](Quest-log2) | CHOP_LOG | ANY | 25 | [Line](Questline-lumberjack) |
| [Woodland Worker](Quest-log3) | CHOP_LOG | ANY | 40 | [Line](Questline-lumberjack) |
| [Axe Apprentice](Quest-log4) | CHOP_LOG | ANY | 60 | [Line](Questline-lumberjack) |
| [Timber Trail](Quest-log-5) | CHOP_LOG | ANY | 85 | [Line](Questline-lumberjack) |
| [Forest Forager](Quest-log6) | CHOP_LOG | ANY | 110 | [Line](Questline-lumberjack) |
| [Canopy Cutter](Quest-log7) | CHOP_LOG | ANY | 140 | [Line](Questline-lumberjack) |
| [Timber Titan](Quest-log8) | CHOP_LOG | ANY | 175 | [Line](Questline-lumberjack) |
| [Heart Of The Forest](Quest-log9) | CHOP_LOG | ANY | 210 | [Line](Questline-lumberjack) |
| [Master Lumberjack](Quest-log10) | CHOP_LOG | ANY | 250 | [Line](Questline-lumberjack) |
| [First Swing](Quest-mine1) | MINE_BLOCK | STONE | 10 | [Line](Questline-mining) |
| [Stone Scraper](Quest-mine2) | MINE_BLOCK | STONE | 25 | [Line](Questline-mining) |
| [Cave Hand](Quest-mine3) | MINE_BLOCK | STONE | 40 | [Line](Questline-mining) |
| [Pickaxe Apprentice](Quest-mine4) | MINE_BLOCK | ANY | 60 | [Line](Questline-mining) |
| [Ore Seeker](Quest-mine5) | MINE_BLOCK | ANY | 85 | [Line](Questline-mining) |
| [Deep Delver](Quest-mine6) | MINE_BLOCK | ANY | 110 | [Line](Questline-mining) |
| [Vein Breaker](Quest-mine7) | MINE_BLOCK | ANY | 140 | [Line](Questline-mining) |
| [Cavern Crusher](Quest-mine8) | MINE_BLOCK | ANY | 175 | [Line](Questline-mining) |
| [Heart Of The Mountain](Quest-mine9) | MINE_BLOCK | ANY | 210 | [Line](Questline-mining) |
| [Master Miner](Quest-mine10) | MINE_BLOCK | ANY | 250 | [Line](Questline-mining) |
| [Rank Up Promotion](Quest-erank-up) | KILL_BOSS | E_RANK_PROMO | 1 | [Line](Questline-erank) |
| [Creepy Crawlies](Quest-erank-spider) | KILL_MOB | SPIDER | 25 | [Line](Questline-erank) |
| [Explosive Whispers](Quest-erank-creeper) | KILL_MOB | CREEPER | 25 | [Line](Questline-erank) |
| [Crypt Purification](Quest-erank-zombie) | KILL_MOB | ZOMBIE | 25 | [Line](Questline-erank) |
| [Into The Boneyard](Quest-erank-skeleton) | KILL_MOB | SKELETON | 25 | [Line](Questline-erank) |
| [Milling About](Quest-erank-harvest1) | HARVEST_CROP | WHEAT | 30 | [Line](Questline-erank) |
| [Supple Sourdough](Quest-erank-bread1) | CRAFT_ITEM | BREAD | 10 | [Line](Questline-erank) |
| [Novice Farmer](Quest-novicefarm) | HARVEST_CROP | WHEAT | 25 | [Line](Questline-greenthumb) |
| [Apprentice Farmer](Quest-apprenticefarm) | HARVEST_CROP | WHEAT | 50 | [Line](Questline-greenthumb) |
| [Initiate Farmer](Quest-initiatefarm) | HARVEST_CROP | WHEAT | 75 | [Line](Questline-greenthumb) |
| [Adept Farmer](Quest-adeptfarm) | HARVEST_CROP | WHEAT | 150 | [Line](Questline-greenthumb) |
| [Vangaurd Farmer](Quest-vangaurdfarm) | HARVEST_CROP | CARROTS | 200 | [Line](Questline-greenthumb) |
| [Elite Farmer](Quest-elitefarm) | HARVEST_CROP | CARROTS | 400 | [Line](Questline-greenthumb) |
| [Champion Farmer](Quest-championfarm) | HARVEST_CROP | POTATOES | 300 | [Line](Questline-greenthumb) |
| [MasterCultivator](Quest-mastercultivator) | HARVEST_CROP | POTATOES | 600 | [Line](Questline-greenthumb) |
| [Elder Farmer](Quest-elder-farmer) | HARVEST_CROP | BEETROOTS | 500 | [Line](Questline-greenthumb) |
| [Mythic Harvestlord](Quest-mythicharvest) | HARVEST_CROP | NETHER_WART | 750 | [Line](Questline-greenthumb) |
| [Of "Cores" It's Corrupted](Quest-erank-core) | CORRUPTION_CORE | CORRUPTION_CORE | 1 | [Line](Questline-erank) |
| [F-Rank: Zombie Patrol](Quest-f-errand-zombie-patrol) | KILL_MOB | ZOMBIE | 12 | [Line](Questline-f-rank-errands) |
| [F-Rank: Skeleton Watch](Quest-f-errand-skeleton-watch) | KILL_MOB | SKELETON | 10 | [Line](Questline-f-rank-errands) |
| [F-Rank: Spider Nests](Quest-f-errand-spider-nests) | KILL_MOB | SPIDER | 10 | [Line](Questline-f-rank-errands) |
| [F-Rank: Livestock Cull](Quest-f-errand-livestock-cull) | KILL_MOB | COW | 12 | [Line](Questline-f-rank-errands) |
| [F-Rank: Coal Delivery](Quest-f-errand-coal-delivery) | MINE_BLOCK | COAL_ORE | 24 | [Line](Questline-f-rank-errands) |
| [F-Rank: Stone Quota](Quest-f-errand-stone-quota) | MINE_BLOCK | STONE | 64 | [Line](Questline-f-rank-errands) |
| [F-Rank: Timber Bundle](Quest-f-errand-timber-bundle) | CHOP_LOG | ANY | 32 | [Line](Questline-f-rank-errands) |
| [F-Rank: Wheat Crates](Quest-f-errand-wheat-crates) | HARVEST_CROP | WHEAT | 40 | [Line](Questline-f-rank-errands) |
| [F-Rank: Carrot Baskets](Quest-f-errand-carrot-baskets) | HARVEST_CROP | CARROTS | 32 | [Line](Questline-f-rank-errands) |
| [F-Rank: Excavation Shift](Quest-f-errand-excavation-shift) | DIG_BLOCK | ANY | 48 | [Line](Questline-f-rank-errands) |
| [F-Rank: Fresh Catch](Quest-f-errand-fresh-catch) | CATCH_FISH | ANY | 8 | [Line](Questline-f-rank-errands) |
| [F-Rank: Road Runner](Quest-f-errand-road-runner) | WALK_DISTANCE | ANY | 1000 | [Line](Questline-f-rank-errands) |
| [F-Rank: Baker's Order](Quest-f-errand-bakers-order) | CRAFT_ITEM | BREAD | 8 | [Line](Questline-f-rank-errands) |
| [F-Rank: Light The Way](Quest-f-errand-light-the-way) | CRAFT_ITEM | TORCH | 32 | [Line](Questline-f-rank-errands) |

## E-Rank quests (32)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [E-Rank: Crypt Clearance](Quest-e-hunt-1) | KILL_MOB | ZOMBIE | 50 | [Line](Questline-e-rank-hunts) |
| [E-Rank: Bone Patrol](Quest-e-hunt-2) | KILL_MOB | SKELETON | 40 | [Line](Questline-e-rank-hunts) |
| [E-Rank: Webbed Roads](Quest-e-hunt-3) | KILL_MOB | SPIDER | 40 | [Line](Questline-e-rank-hunts) |
| [E-Rank: Powder Watch](Quest-e-hunt-4) | KILL_MOB | CREEPER | 30 | [Line](Questline-e-rank-hunts) |
| [E-Rank: Coal Commission](Quest-e-delve-1) | MINE_BLOCK | COAL_ORE | 96 | [Line](Questline-e-rank-delving) |
| [E-Rank: First Iron Order](Quest-e-delve-2) | MINE_BLOCK | IRON_ORE | 64 | [Line](Questline-e-rank-delving) |
| [E-Rank: Roadwork Detail](Quest-e-delve-3) | DIG_BLOCK | ANY | 256 | [Line](Questline-e-rank-delving) |
| [E-Rank: Level 1 Core Purge](Quest-e-delve-4) | CORRUPTION_CORE | LEVEL_1 | 1 | [Line](Questline-e-rank-delving) |
| [E-Rank: Timber for Shelter](Quest-e-supply-1) | CHOP_LOG | ANY | 128 | [Line](Questline-e-rank-supply) |
| [E-Rank: Breadbasket Duty](Quest-e-supply-2) | HARVEST_CROP | WHEAT | 192 | [Line](Questline-e-rank-supply) |
| [E-Rank: Guild Rations](Quest-e-supply-3) | CRAFT_ITEM | BREAD | 32 | [Line](Questline-e-rank-supply) |
| [E-Rank: Militia Shields](Quest-e-supply-4) | CRAFT_ITEM | SHIELD | 2 | [Line](Questline-e-rank-supply) |
| [E-Rank: Roads of the Realm](Quest-e-path-1) | WALK_DISTANCE | ANY | 3500 | [Line](Questline-e-rank-pathfinder) |
| [E-Rank: Angler Survey](Quest-e-path-2) | CATCH_FISH | ANY | 30 | [Line](Questline-e-rank-pathfinder) |
| [E-Rank: Arcane Fieldwork](Quest-e-path-3) | CAST_SPELL | ANY | 25 | [Line](Questline-e-rank-pathfinder) |
| [E-Rank: Corruption Response](Quest-e-path-4) | CORRUPTION_CORE | ANY | 2 | [Line](Questline-e-rank-pathfinder) |
| [E-Rank: Voice of the Guild](Quest-e-standing-1) | VOTE | ANY | 5 | [Line](Questline-e-rank-standing) |
| [E-Rank: Guild Contribution](Quest-e-standing-2) | PAY_MONEY | ANY | 10000 | [Line](Questline-e-rank-standing) |
| [E-Rank: Flame Discipline](Quest-e-standing-3) | CAST_SPELL | FLAME | 20 | [Line](Questline-e-rank-standing) |
| [E-Rank: Gravebound Champion Contract](Quest-e-standing-4) | KILL_BOSS | GRAVEBOUND_CHAMPION | 1 | [Line](Questline-e-rank-standing) |
| [I'm Too Stoned For This](Quest-drank-mine-any) | MINE_BLOCK | ANY | 5000 | [Line](Questline-drank) |
| [It's Coal-d Down Here](Quest-drank-coal) | MINE_BLOCK | COAL_ORE | 256 | [Line](Questline-drank) |
| [There's No Iron-ic Name For This One](Quest-drank-iron) | MINE_BLOCK | IRON_ORE | 128 | [Line](Questline-drank) |
| [Least I Ain't A Gold Digger](Quest-drank-gold) | MINE_BLOCK | GOLD_ORE | 64 | [Line](Questline-drank) |
| [I Think I Might Die-Mon](Quest-drank-diamond) | MINE_BLOCK | DIAMOND_ORE | 32 | [Line](Questline-drank) |
| [Why Is All This Old Trash Down Here?!](Quest-drank-debris) | MINE_BLOCK | ANCIENT_DEBRIS | 16 | [Line](Questline-drank) |
| [Okay Yeah, This One Is Iron-ic](Quest-drank-smelt-iron) | SMELT_ITEM | IRON_INGOT | 128 | [Line](Questline-drank) |
| [I Feel Like A Piglin](Quest-drank-smelt-gold) | SMELT_ITEM | GOLD_INGOT | 64 | [Line](Questline-drank) |
| [I've Nether Seen Scrap Like This](Quest-drank-smelt-scrap) | SMELT_ITEM | NETHERITE_SCRAP | 16 | [Line](Questline-drank) |
| [Guild Examination Fee](Quest-drank-money) | PAY_MONEY | ANY | 25000 | [Line](Questline-drank) |
| [A Vote For D-Rank](Quest-drank-votes) | VOTE | ANY | 20 | [Line](Questline-drank) |
| [D Stands For Don't Touch MEE!!](Quest-drank-boss) | KILL_BOSS | D_RANK_PROMO | 1 | [Line](Questline-drank) |

## D-Rank quests (31)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [D-Rank: Desert Purge](Quest-d-hunt-1) | KILL_MOB | HUSK | 80 | [Line](Questline-d-rank-hunts) |
| [D-Rank: Sunken Patrol](Quest-d-hunt-2) | KILL_MOB | DROWNED | 65 | [Line](Questline-d-rank-hunts) |
| [D-Rank: Night Eyes](Quest-d-hunt-3) | KILL_MOB | ENDERMAN | 50 | [Line](Questline-d-rank-hunts) |
| [D-Rank: Coven Breaker](Quest-d-hunt-4) | KILL_MOB | WITCH | 35 | [Line](Questline-d-rank-hunts) |
| [D-Rank: Ironbound Reserve](Quest-d-delve-1) | MINE_BLOCK | IRON_ORE | 128 | [Line](Questline-d-rank-delving) |
| [D-Rank: Goldvein Contract](Quest-d-delve-2) | MINE_BLOCK | GOLD_ORE | 64 | [Line](Questline-d-rank-delving) |
| [D-Rank: Frontier Excavation](Quest-d-delve-3) | DIG_BLOCK | ANY | 512 | [Line](Questline-d-rank-delving) |
| [D-Rank: Level 2 Core Purge](Quest-d-delve-4) | CORRUPTION_CORE | LEVEL_2 | 1 | [Line](Questline-d-rank-delving) |
| [D-Rank: Fortification Timber](Quest-d-supply-1) | CHOP_LOG | ANY | 256 | [Line](Questline-d-rank-supply) |
| [D-Rank: Potato Stores](Quest-d-supply-2) | HARVEST_CROP | POTATOES | 256 | [Line](Questline-d-rank-supply) |
| [D-Rank: Archive Expansion](Quest-d-supply-3) | CRAFT_ITEM | BOOKSHELF | 16 | [Line](Questline-d-rank-supply) |
| [D-Rank: Forge Anvils](Quest-d-supply-4) | CRAFT_ITEM | ANVIL | 2 | [Line](Questline-d-rank-supply) |
| [D-Rank: Roads of the Realm](Quest-d-path-1) | WALK_DISTANCE | ANY | 7000 | [Line](Questline-d-rank-pathfinder) |
| [D-Rank: Angler Survey](Quest-d-path-2) | CATCH_FISH | ANY | 55 | [Line](Questline-d-rank-pathfinder) |
| [D-Rank: Arcane Fieldwork](Quest-d-path-3) | CAST_SPELL | ANY | 45 | [Line](Questline-d-rank-pathfinder) |
| [D-Rank: Corruption Response](Quest-d-path-4) | CORRUPTION_CORE | ANY | 3 | [Line](Questline-d-rank-pathfinder) |
| [D-Rank: Voice of the Guild](Quest-d-standing-1) | VOTE | ANY | 15 | [Line](Questline-d-rank-standing) |
| [D-Rank: Guild Contribution](Quest-d-standing-2) | PAY_MONEY | ANY | 25000 | [Line](Questline-d-rank-standing) |
| [D-Rank: Storm Discipline](Quest-d-standing-3) | CAST_SPELL | LIGHTNING | 30 | [Line](Questline-d-rank-standing) |
| [D-Rank: Dune Reaver Contract](Quest-d-standing-4) | KILL_BOSS | DUNE_REAVER | 1 | [Line](Questline-d-rank-standing) |
| [This Is A Rocky Start](Quest-crank-gravel) | DIG_BLOCK | GRAVEL | 500 | [Line](Questline-crank) |
| [At Least I'm Not So Soulless Now](Quest-crank-soul-sand) | DIG_BLOCK | SOUL_SAND | 750 | [Line](Questline-crank) |
| [Of Course It Is Called Touch Grass](Quest-crank-grass) | DIG_BLOCK | GRASS_BLOCK | 1000 | [Line](Questline-crank) |
| [Time To Get Dirty ;)](Quest-crank-dirt) | DIG_BLOCK | DIRT | 1500 | [Line](Questline-crank) |
| [Don't Fall In](Quest-crank-chests) | STATISTIC | CHEST_OPENED | 1500 | [Line](Questline-crank) |
| [It Needs Some WD40 Now](Quest-crank-doors) | STATISTIC | DOORS_OPENED | 2000 | [Line](Questline-crank) |
| [On The Road Again](Quest-crank-travel) | WALK_DISTANCE | ANY | 5000 | [Line](Questline-crank) |
| [It's Too Early For Them There Horns!](Quest-crank-raids) | STATISTIC | RAID_WIN | 10 | [Line](Questline-crank) |
| [Guild Examination Fee](Quest-crank-money) | PAY_MONEY | ANY | 75000 | [Line](Questline-crank) |
| [A Vote For C-Rank](Quest-crank-votes) | VOTE | ANY | 40 | [Line](Questline-crank) |
| [C Is For Crap, I'm Screwed!](Quest-crank-boss) | KILL_BOSS | C_RANK_PROMO | 1 | [Line](Questline-crank) |

## C-Rank quests (34)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [C-Rank: Raid Suppression](Quest-c-hunt-1) | KILL_MOB | PILLAGER | 100 | [Line](Questline-c-rank-hunts) |
| [C-Rank: Axe Guard](Quest-c-hunt-2) | KILL_MOB | VINDICATOR | 55 | [Line](Questline-c-rank-hunts) |
| [C-Rank: Blazing Incursion](Quest-c-hunt-3) | KILL_MOB | BLAZE | 90 | [Line](Questline-c-rank-hunts) |
| [C-Rank: Temple Watch](Quest-c-hunt-4) | KILL_MOB | GUARDIAN | 75 | [Line](Questline-c-rank-hunts) |
| [C-Rank: Redstone Mandate](Quest-c-delve-1) | MINE_BLOCK | REDSTONE_ORE | 256 | [Line](Questline-c-rank-delving) |
| [C-Rank: Diamond Authority](Quest-c-delve-2) | MINE_BLOCK | DIAMOND_ORE | 48 | [Line](Questline-c-rank-delving) |
| [C-Rank: Guild Earthworks](Quest-c-delve-3) | DIG_BLOCK | ANY | 1024 | [Line](Questline-c-rank-delving) |
| [C-Rank: Level 3 Core Purge](Quest-c-delve-4) | CORRUPTION_CORE | LEVEL_3 | 1 | [Line](Questline-c-rank-delving) |
| [C-Rank: Heartland Timber](Quest-c-supply-1) | CHOP_LOG | ANY | 384 | [Line](Questline-c-rank-supply) |
| [C-Rank: Caravan Produce](Quest-c-supply-2) | HARVEST_CROP | CARROTS | 384 | [Line](Questline-c-rank-supply) |
| [C-Rank: Enchanting Hall](Quest-c-supply-3) | CRAFT_ITEM | ENCHANTING_TABLE | 2 | [Line](Questline-c-rank-supply) |
| [C-Rank: Secure Storage](Quest-c-supply-4) | CRAFT_ITEM | ENDER_CHEST | 8 | [Line](Questline-c-rank-supply) |
| [C-Rank: Roads of the Realm](Quest-c-path-1) | WALK_DISTANCE | ANY | 14000 | [Line](Questline-c-rank-pathfinder) |
| [C-Rank: Angler Survey](Quest-c-path-2) | CATCH_FISH | ANY | 90 | [Line](Questline-c-rank-pathfinder) |
| [C-Rank: Arcane Fieldwork](Quest-c-path-3) | CAST_SPELL | ANY | 75 | [Line](Questline-c-rank-pathfinder) |
| [C-Rank: Corruption Response](Quest-c-path-4) | CORRUPTION_CORE | ANY | 5 | [Line](Questline-c-rank-pathfinder) |
| [C-Rank: Voice of the Guild](Quest-c-standing-1) | VOTE | ANY | 30 | [Line](Questline-c-rank-standing) |
| [C-Rank: Guild Contribution](Quest-c-standing-2) | PAY_MONEY | ANY | 50000 | [Line](Questline-c-rank-standing) |
| [C-Rank: Frost Discipline](Quest-c-standing-3) | CAST_SPELL | ICE | 45 | [Line](Questline-c-rank-standing) |
| [C-Rank: Frostfang Huntmaster Contract](Quest-c-standing-4) | KILL_BOSS | FROSTFANG_HUNTMASTER | 1 | [Line](Questline-c-rank-standing) |
| [Loggers Unite!](Quest-brank-oak) | CHOP_LOG | OAK_LOG | 1000 | [Line](Questline-brank) |
| [This Is A Birch To Do](Quest-brank-birch) | CHOP_LOG | BIRCH_LOG | 1000 | [Line](Questline-brank) |
| [Acacia Didn't Know...](Quest-brank-acacia) | CHOP_LOG | ACACIA_LOG | 1000 | [Line](Questline-brank) |
| [Real Men Use Pink](Quest-brank-cherry) | CHOP_LOG | CHERRY_LOG | 1500 | [Line](Questline-brank) |
| [Night Shift Loggers Unite?!](Quest-brank-pale-oak) | CHOP_LOG | PALE_OAK_LOG | 2000 | [Line](Questline-brank) |
| [There's Not Mush-room Left Here](Quest-brank-dark-oak) | CHOP_LOG | DARK_OAK_LOG | 2000 | [Line](Questline-brank) |
| [Well That Really Spruce'd The Place Up](Quest-brank-spruce) | CHOP_LOG | SPRUCE_LOG | 2500 | [Line](Questline-brank) |
| [A Parrot Those Would Look Reaaal Nice](Quest-brank-jungle) | CHOP_LOG | JUNGLE_LOG | 3000 | [Line](Questline-brank) |
| [Storage? What's That?](Quest-brank-chests) | CRAFT_ITEM | CHEST | 1000 | [Line](Questline-brank) |
| [Now You're Gonna Die-Mon](Quest-brank-diamond-axes) | CRAFT_ITEM | DIAMOND_AXE | 25 | [Line](Questline-brank) |
| [Nether Thought That Scrap'd Make A Good Axe](Quest-brank-netherite-axes) | SMITH_ITEM | NETHERITE_AXE | 5 | [Line](Questline-brank) |
| [Guild Examination Fee](Quest-brank-money) | PAY_MONEY | ANY | 225000 | [Line](Questline-brank) |
| [A Vote For B-Rank](Quest-brank-votes) | VOTE | ANY | 60 | [Line](Questline-brank) |
| [B Is For Back, Foul Demon!!!!](Quest-brank-boss) | KILL_BOSS | B_RANK_PROMO | 1 | [Line](Questline-brank) |

## B-Rank quests (31)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [B-Rank: Fortress Cull](Quest-b-hunt-1) | KILL_MOB | WITHER_SKELETON | 120 | [Line](Questline-b-rank-hunts) |
| [B-Rank: Bastion Breach](Quest-b-hunt-2) | KILL_MOB | PIGLIN_BRUTE | 45 | [Line](Questline-b-rank-hunts) |
| [B-Rank: End City Sweep](Quest-b-hunt-3) | KILL_MOB | SHULKER | 60 | [Line](Questline-b-rank-hunts) |
| [B-Rank: Night-Sky Purge](Quest-b-hunt-4) | KILL_MOB | PHANTOM | 100 | [Line](Questline-b-rank-hunts) |
| [B-Rank: Diamond War Chest](Quest-b-delve-1) | MINE_BLOCK | DIAMOND_ORE | 96 | [Line](Questline-b-rank-delving) |
| [B-Rank: Ancient Fragments](Quest-b-delve-2) | MINE_BLOCK | ANCIENT_DEBRIS | 32 | [Line](Questline-b-rank-delving) |
| [B-Rank: Soul Valley Works](Quest-b-delve-3) | DIG_BLOCK | SOUL_SAND | 1024 | [Line](Questline-b-rank-delving) |
| [B-Rank: Level 5 Core Purge](Quest-b-delve-4) | CORRUPTION_CORE | LEVEL_5 | 1 | [Line](Questline-b-rank-delving) |
| [B-Rank: Warfront Timber](Quest-b-supply-1) | CHOP_LOG | ANY | 640 | [Line](Questline-b-rank-supply) |
| [B-Rank: Alchemical Stores](Quest-b-supply-2) | HARVEST_CROP | NETHER_WART | 512 | [Line](Questline-b-rank-supply) |
| [B-Rank: Elite Provisions](Quest-b-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 16 | [Line](Questline-b-rank-supply) |
| [B-Rank: Anchor Reserve](Quest-b-supply-4) | CRAFT_ITEM | RESPAWN_ANCHOR | 4 | [Line](Questline-b-rank-supply) |
| [B-Rank: Roads of the Realm](Quest-b-path-1) | WALK_DISTANCE | ANY | 24000 | [Line](Questline-b-rank-pathfinder) |
| [B-Rank: Angler Survey](Quest-b-path-2) | CATCH_FISH | ANY | 140 | [Line](Questline-b-rank-pathfinder) |
| [B-Rank: Arcane Fieldwork](Quest-b-path-3) | CAST_SPELL | ANY | 115 | [Line](Questline-b-rank-pathfinder) |
| [B-Rank: Corruption Response](Quest-b-path-4) | CORRUPTION_CORE | ANY | 8 | [Line](Questline-b-rank-pathfinder) |
| [B-Rank: Voice of the Guild](Quest-b-standing-1) | VOTE | ANY | 50 | [Line](Questline-b-rank-standing) |
| [B-Rank: Guild Contribution](Quest-b-standing-2) | PAY_MONEY | ANY | 100000 | [Line](Questline-b-rank-standing) |
| [B-Rank: Greater Flame Mastery](Quest-b-standing-3) | CAST_SPELL | GREATER_FIRE | 40 | [Line](Questline-b-rank-standing) |
| [B-Rank: Frost Warden Contract](Quest-b-standing-4) | KILL_BOSS | FROST_WARDEN | 1 | [Line](Questline-b-rank-standing) |
| [Wither You Like It Or Not](Quest-arank-wither-skeletons) | KILL_MOB | WITHER_SKELETON | 250 | [Line](Questline-arank) |
| [Ender The Line](Quest-arank-endermen) | KILL_MOB | ENDERMAN | 300 | [Line](Questline-arank) |
| [Brute Force And Ignorance](Quest-arank-brutes) | KILL_MOB | PIGLIN_BRUTE | 150 | [Line](Questline-arank) |
| [Ravaging Reviews](Quest-arank-ravagers) | KILL_MOB | RAVAGER | 50 | [Line](Questline-arank) |
| [A Titanic Mistake](Quest-arank-titans) | KILL_BOSS | INFERNAL_TITAN | 3 | [Line](Questline-arank) |
| [Spell It Out For Me](Quest-arank-spells) | CAST_SPELL | ANY | 750 | [Line](Questline-arank) |
| [Corruption Has Peaked](Quest-arank-cores) | CORRUPTION_CORE | LEVEL_7 | 5 | [Line](Questline-arank) |
| [Nether Say Nether Again](Quest-arank-swords) | SMITH_ITEM | NETHERITE_SWORD | 10 | [Line](Questline-arank) |
| [A Small Guild Donation... Apparently](Quest-arank-money) | PAY_MONEY | ANY | 750000 | [Line](Questline-arank) |
| [A Vote Of Absolute Confidence](Quest-arank-votes) | VOTE | ANY | 100 | [Line](Questline-arank) |
| [A Is For Absolutely Not!](Quest-arank-boss) | KILL_BOSS | A_RANK_PROMO | 1 | [Line](Questline-arank) |

## A-Rank quests (32)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [A-Rank: Evoker Eradication](Quest-a-hunt-1) | KILL_MOB | EVOKER | 65 | [Line](Questline-a-rank-hunts) |
| [A-Rank: Monument Breaker](Quest-a-hunt-2) | KILL_MOB | ELDER_GUARDIAN | 6 | [Line](Questline-a-rank-hunts) |
| [A-Rank: Siegebreaker](Quest-a-hunt-3) | KILL_MOB | RAVAGER | 24 | [Line](Questline-a-rank-hunts) |
| [A-Rank: Deep Dark Mandate](Quest-a-hunt-4) | KILL_MOB | WARDEN | 3 | [Line](Questline-a-rank-hunts) |
| [A-Rank: Netherite Mandate](Quest-a-delve-1) | MINE_BLOCK | ANCIENT_DEBRIS | 64 | [Line](Questline-a-rank-delving) |
| [A-Rank: Emerald Sovereignty](Quest-a-delve-2) | MINE_BLOCK | EMERALD_ORE | 64 | [Line](Questline-a-rank-delving) |
| [A-Rank: Royal Excavation](Quest-a-delve-3) | DIG_BLOCK | ANY | 2048 | [Line](Questline-a-rank-delving) |
| [A-Rank: Level 7 Core Purge](Quest-a-delve-4) | CORRUPTION_CORE | LEVEL_7 | 1 | [Line](Questline-a-rank-delving) |
| [A-Rank: Citadel Timber](Quest-a-supply-1) | CHOP_LOG | ANY | 960 | [Line](Questline-a-rank-supply) |
| [A-Rank: Infernal Cultivation](Quest-a-supply-2) | HARVEST_CROP | NETHER_WART | 768 | [Line](Questline-a-rank-supply) |
| [A-Rank: Champion Provisions](Quest-a-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 32 | [Line](Questline-a-rank-supply) |
| [A-Rank: Guild Beacons](Quest-a-supply-4) | CRAFT_ITEM | BEACON | 4 | [Line](Questline-a-rank-supply) |
| [A-Rank: Roads of the Realm](Quest-a-path-1) | WALK_DISTANCE | ANY | 40000 | [Line](Questline-a-rank-pathfinder) |
| [A-Rank: Angler Survey](Quest-a-path-2) | CATCH_FISH | ANY | 220 | [Line](Questline-a-rank-pathfinder) |
| [A-Rank: Arcane Fieldwork](Quest-a-path-3) | CAST_SPELL | ANY | 175 | [Line](Questline-a-rank-pathfinder) |
| [A-Rank: Corruption Response](Quest-a-path-4) | CORRUPTION_CORE | ANY | 12 | [Line](Questline-a-rank-pathfinder) |
| [A-Rank: Voice of the Guild](Quest-a-standing-1) | VOTE | ANY | 75 | [Line](Questline-a-rank-standing) |
| [A-Rank: Guild Contribution](Quest-a-standing-2) | PAY_MONEY | ANY | 200000 | [Line](Questline-a-rank-standing) |
| [A-Rank: Tempest Mastery](Quest-a-standing-3) | CAST_SPELL | GREATER_LIGHTNING | 55 | [Line](Questline-a-rank-standing) |
| [A-Rank: Infernal Titan Contract](Quest-a-standing-4) | KILL_BOSS | INFERNAL_TITAN | 1 | [Line](Questline-a-rank-standing) |
| [Warden Your Step](Quest-srank-wardens) | KILL_MOB | WARDEN | 10 | [Line](Questline-srank) |
| [Withering Heights](Quest-srank-wither-skeletons) | KILL_MOB | WITHER_SKELETON | 500 | [Line](Questline-srank) |
| [This Boss Again?!](Quest-srank-titans) | KILL_BOSS | INFERNAL_TITAN | 5 | [Line](Questline-srank) |
| [Ancient Problems Require Ancient Debris](Quest-srank-debris) | MINE_BLOCK | ANCIENT_DEBRIS | 256 | [Line](Questline-srank) |
| [Netherite Or Never](Quest-srank-swords) | SMITH_ITEM | NETHERITE_SWORD | 25 | [Line](Questline-srank) |
| [I Cast Everything](Quest-srank-spells) | CAST_SPELL | ANY | 1500 | [Line](Questline-srank) |
| [Corruption's Final Form](Quest-srank-cores) | CORRUPTION_CORE | LEVEL_10 | 10 | [Line](Questline-srank) |
| [Around The World And Back Again](Quest-srank-travel) | WALK_DISTANCE | ANY | 100000 | [Line](Questline-srank) |
| [Raid, Rinse, Repeat](Quest-srank-raids) | STATISTIC | RAID_WIN | 25 | [Line](Questline-srank) |
| [The Guild Owns My Wallet](Quest-srank-money) | PAY_MONEY | ANY | 2000000 | [Line](Questline-srank) |
| [The People Have Spoken](Quest-srank-votes) | VOTE | ANY | 150 | [Line](Questline-srank) |
| [S Is For Send Help!](Quest-srank-boss) | KILL_BOSS | S_RANK_PROMO | 1 | [Line](Questline-srank) |

## S-Rank quests (20)

| Quest | Type | Target | Amount | Questline |
| --- | --- | --- | --- | --- |
| [S-Rank: Nether Legion](Quest-s-hunt-1) | KILL_MOB | WITHER_SKELETON | 300 | [Line](Questline-s-rank-hunts) |
| [S-Rank: Void Extermination](Quest-s-hunt-2) | KILL_MOB | ENDERMAN | 350 | [Line](Questline-s-rank-hunts) |
| [S-Rank: Silence the Deep](Quest-s-hunt-3) | KILL_MOB | WARDEN | 6 | [Line](Questline-s-rank-hunts) |
| [S-Rank: Wither Extinction](Quest-s-hunt-4) | KILL_MOB | WITHER | 4 | [Line](Questline-s-rank-hunts) |
| [S-Rank: Mythic Netherite Reserve](Quest-s-delve-1) | MINE_BLOCK | ANCIENT_DEBRIS | 128 | [Line](Questline-s-rank-delving) |
| [S-Rank: Obsidian Dominion](Quest-s-delve-2) | MINE_BLOCK | OBSIDIAN | 512 | [Line](Questline-s-rank-delving) |
| [S-Rank: Worldshaper Contract](Quest-s-delve-3) | DIG_BLOCK | ANY | 4096 | [Line](Questline-s-rank-delving) |
| [S-Rank: Level 10 Core Purge](Quest-s-delve-4) | CORRUPTION_CORE | LEVEL_10 | 1 | [Line](Questline-s-rank-delving) |
| [S-Rank: Worldtree Timber](Quest-s-supply-1) | CHOP_LOG | ANY | 1500 | [Line](Questline-s-rank-supply) |
| [S-Rank: Legendary Harvest](Quest-s-supply-2) | HARVEST_CROP | NETHER_WART | 1200 | [Line](Questline-s-rank-supply) |
| [S-Rank: Heroic Provisions](Quest-s-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 64 | [Line](Questline-s-rank-supply) |
| [S-Rank: Beacon Constellation](Quest-s-supply-4) | CRAFT_ITEM | BEACON | 8 | [Line](Questline-s-rank-supply) |
| [S-Rank: Roads of the Realm](Quest-s-path-1) | WALK_DISTANCE | ANY | 65000 | [Line](Questline-s-rank-pathfinder) |
| [S-Rank: Angler Survey](Quest-s-path-2) | CATCH_FISH | ANY | 350 | [Line](Questline-s-rank-pathfinder) |
| [S-Rank: Arcane Fieldwork](Quest-s-path-3) | CAST_SPELL | ANY | 275 | [Line](Questline-s-rank-pathfinder) |
| [S-Rank: Corruption Response](Quest-s-path-4) | CORRUPTION_CORE | ANY | 20 | [Line](Questline-s-rank-pathfinder) |
| [S-Rank: Voice of the Guild](Quest-s-standing-1) | VOTE | ANY | 100 | [Line](Questline-s-rank-standing) |
| [S-Rank: Guild Contribution](Quest-s-standing-2) | PAY_MONEY | ANY | 400000 | [Line](Questline-s-rank-standing) |
| [S-Rank: Absolute Frost Mastery](Quest-s-standing-3) | CAST_SPELL | GREATER_ICE | 80 | [Line](Questline-s-rank-standing) |
| [S-Rank: Demon King Contract](Quest-s-standing-4) | KILL_BOSS | DEMON_KING | 1 | [Line](Questline-s-rank-standing) |


[All questlines](Quest-Lines) · [Promotion exams](Promotion-Exams) · [Quest wall](Interactive-Quest-Walls)

---

[← Wiki home](Home) · [All pages](All-Pages)
