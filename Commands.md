# Player Commands

<!--StartFragment-->
Command | Permission | Description
-- | -- | --
/profile | none | Displays the player information menu, where you can view your Stats, Skills, Rank Path, Progress, milestones, etc.
/stats | none | Alternative to display the player information menu, where you can view your stats, skills, rank path, progress, achievements, etc.
/lc stats | none | Alternative to display the player information menu, where you can view your stats, skills, rank path, progress, achievements, etc.
/lc forge | none | Displays the Forge menu where you can upgrade your weapons and armor.
/lc rank | none | Displays the Rank Path menu, here you can see the information for each Rank Path and choose one.
/lc rank info | none | Displays information about the rank path you chose, the title it entails, and the player's overall level.
/lc guide | none | Displays a LevelCraft quick guide within the game
/lc prestige | none | Displays the prestige menu where you can reset your level in exchange for souls
 
<!--EndFragment-->

***

# Admin Commands

<!--StartFragment-->
Command | Permission | Description
-- | -- | --
/lc admin | none | Displays a player administration menu for admins. In this menu, you can add or remove skill levels for the player, reset their prestige, add souls, reset their stats, change their Rank Path, and more.
/lc admin reload | none | Command to reload the plugin configuration.
/lc admin reset `<player>` | none | Command to reset all player skills, this will make all of their skills level 1.
/lc admin set `<player>` `<skill>` `<level>` | none | Command to set the required level for an individual skill. Where `Skill` is one of the 11 available skills (Combat, Mining, Woodcutting, Farming, Fishing, Hunting, Smithing, Exploration, Excavation, Crafting, Runesmith) and `Level` is the required level (maximum 50).
/lc admin set `<player>` all `<level>` | none | Command to set the level of all player skills at once.
/lc admin item `<player>` `<material>` `<rarity>` | none | Command to give a player a custom item. Where `material` refers to the materials used for weapons and armor in Minecraft (leather, iron, diamond, etc.) and `rarity` refers to the available rarity (Common, Uncommon, Rare, Epic, Legendary, Mastercraft).
/lc admin rune `<player>` `<rune>` `<mount>` | none | Displays a LevelCraft quick guide within the game
/lc admin frag `<amount>` | none | Command to give a player a certain number of runes. Where `Rune` refers to the rune type (Flame, Healing, Ice, Lightning, Greater_fire, Greater_healing, Greater_ice, Greater_lightning) and `amount` is the number of runes you wish to give.
/lc admin blood `<mobs-Players-all>` `<On-Off-Toggle>` | none | Command to change the state of the blood effect to On, Off, or Toggled, for Mobs, players, or both.
/lc admin pvp | none | Command to disable or enable PvP between players; this will also enable experience gained from killing a player.

<!--EndFragment-->