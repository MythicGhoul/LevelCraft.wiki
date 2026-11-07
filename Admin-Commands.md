# Complete Admin Command Reference

*[Commands](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/me/Ghoul/LevelCraft/LevelCraftCommand.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

All admin commands require the relevant administrator permission. The base dispatcher requires `lc.admin`; quest editing additionally checks `lc.admin.quests` and boss operations may check `lc.admin.boss`.

| Command | Function | Category |
| --- | --- | --- |
| [`/lc admin`](Admin-Commands-Admin) | Open admin GUI. | Admin |
| [`/lc admin reload`](Admin-Commands-Settings) | Reload supported configuration files/managers. | Settings |
| [`/lc admin xpcrystal <player> <skill\|random\|all> [amount]`](Admin-Commands-Progression) | Give skill XP crystals. | Progression |
| [`/lc admin xpcrystal reload`](Admin-Commands-Progression) | Reload ExpCrystals.yml. | Progression |
| [`/lc admin xpevent start <duration> [multiplier]`](Admin-Commands-Events) | Start XP multiplier event. | Events |
| [`/lc admin xpevent status`](Admin-Commands-Events) | Show XP event status. | Events |
| [`/lc admin xpevent stop`](Admin-Commands-Events) | Stop active XP event. | Events |
| [`/lc admin villager ...`](Admin-Commands-NPCs) | NPC create/edit/move/shop/remove/teleport/reload manager. | NPCs |
| [`/lc admin guildloot <list\|id\|all> [player] [amount]`](Admin-Commands-Economy) | Give/check Guild Loot IDs. | Economy |
| [`/lc admin shrine spawn`](Admin-Commands-World) | Attempt to spawn a shrine near you. | World |
| [`/lc admin encounter list`](Admin-Commands-World) | List encounter templates. | World |
| [`/lc admin encounter spawn <id\|random>`](Admin-Commands-World) | Trigger encounter near admin. | World |
| [`/lc admin encounter clear`](Admin-Commands-World) | Clean up active encounter. | World |
| [`/lc admin pathsign <path>`](Admin-Commands-Onboarding) | Create managed path selection sign. | Onboarding |
| [`/lc admin pathsign remove <path>`](Admin-Commands-Onboarding) | Remove bound path sign. | Onboarding |
| [`/lc admin pathsign list`](Admin-Commands-Onboarding) | Show path sign bindings. | Onboarding |
| [`/lc admin pathsign cancel`](Admin-Commands-Onboarding) | Cancel sign creation. | Onboarding |
| [`/lc admin pathsign reload`](Admin-Commands-Onboarding) | Reload sign bindings. | Onboarding |
| [`/lc admin racesign <race>`](Admin-Commands-Onboarding) | Create managed race selection sign. | Onboarding |
| [`/lc admin racesign remove <race>`](Admin-Commands-Onboarding) | Remove bound race sign. | Onboarding |
| [`/lc admin racesign list`](Admin-Commands-Onboarding) | List managed race signs. | Onboarding |
| [`/lc admin racesign cancel`](Admin-Commands-Onboarding) | Cancel placement. | Onboarding |
| [`/lc admin racesign reload`](Admin-Commands-Onboarding) | Reload bindings. | Onboarding |
| [`/lc admin onboarding race <pos1\|pos2\|return\|info>`](Admin-Commands-Onboarding) | Define race room and return point. | Onboarding |
| [`/lc admin onboarding path <pos1\|pos2\|return\|info>`](Admin-Commands-Onboarding) | Define path room and return point. | Onboarding |
| [`/lc admin onboarding <info\|reset\|complete\|enable\|disable>`](Admin-Commands-Onboarding) | Manage onboarding progression. | Onboarding |
| [`/lc admin racereset <player>`](Admin-Commands-Progression) | Reset chosen race. | Progression |
| [`/lc admin raceset <player> <race>`](Admin-Commands-Progression) | Override a player race. | Progression |
| [`/lc admin pathreset <player>`](Admin-Commands-Progression) | Reset selected path. | Progression |
| [`/lc admin starterkit <player>`](Admin-Commands-Progression) | Give starter equipment/food. | Progression |
| [`/lc admin corruption ...`](Admin-Commands-World) | Create/cleanse/remove/level/spread/teleport/item/sign operations. | World |
| [`/lc admin mana <player> <set\|add\|remove> <amount>`](Admin-Commands-Magic) | Adjust mana. | Magic |
| [`/lc admin quests editor`](Admin-Commands-Quests) | In-game quest and questline editor. | Quests |
| [`/lc admin quests reload`](Admin-Commands-Quests) | Reload quest config and data. | Quests |
| [`/lc admin quests give <player> <quest>`](Admin-Commands-Quests) | Accept a quest for target. | Quests |
| [`/lc admin quests remove <player> <quest>`](Admin-Commands-Quests) | Remove active quest. | Quests |
| [`/lc admin quests reset <player>`](Admin-Commands-Quests) | Reset player quest state. | Quests |
| [`/lc admin souls <player> <amount>`](Admin-Commands-Economy) | Set or award player soul storage. | Economy |
| [`/lc admin addlevel <player> <skill\|all> <amount>`](Admin-Commands-Progression) | Add skill levels. | Progression |
| [`/lc admin misc list`](Admin-Commands-Items) | List all custom misc item IDs. | Items |
| [`/lc admin misc <item> [player] [amount]`](Admin-Commands-Items) | Give specific custom item. | Items |
| [`/lc admin misc all [player]`](Admin-Commands-Items) | Give entire set of misc items. | Items |
| [`/lc admin bomb list`](Admin-Commands-Items) | List bomb tiers. | Items |
| [`/lc admin bomb <player> <bomb\|all> [amount]`](Admin-Commands-Items) | Give throwable bomb. | Items |
| [`/lc admin furnace list`](Admin-Commands-Items) | List furnace tiers. | Items |
| [`/lc admin furnace <player> <tier\|all> [amount]`](Admin-Commands-Items) | Give custom furnace. | Items |
| [`/lc admin scale <player> <scale>`](Admin-Commands-Progression) | Set health display scale. | Progression |
| [`/lc admin scale reset <player>`](Admin-Commands-Progression) | Reset health display. | Progression |
| [`/lc admin discordtest`](Admin-Commands-Integrations) | Test configured notification. | Integrations |
| [`/lc admin mob <mobname>`](Admin-Commands-World) | Debug spawn supported mob. | World |
| [`/lc admin gem <player> <gem\|all>`](Admin-Commands-Items) | Give socket gem. | Items |
| [`/lc admin pvp`](Admin-Commands-World) | Check/toggle supported PvP debug state. | World |
| [`/lc admin wand <player> [initialSpell]`](Admin-Commands-Magic) | Give universal Arcane Wand. | Magic |
| [`/lc admin tome <player> <spell> [amount]`](Admin-Commands-Magic) | Give spell tome(s). | Magic |
| [`/lc admin learnspells <player> <spell\|all>`](Admin-Commands-Magic) | Unlock a spell/all spells. | Magic |
| [`/lc admin forgetspells <player> <spell\|all>`](Admin-Commands-Magic) | Revoke known spell(s). | Magic |
| [`/lc admin boss ...`](Admin-Commands-Bosses) | Spawn/edit/list a configured boss; manage spawners. | Bosses |
| [`/lc admin blood <mobs\|players\|all> <on\|off\|toggle>`](Admin-Commands-Settings) | Toggle cosmetic blood effect settings. | Settings |
| [`/lc admin frag <player> <amount>`](Admin-Commands-Economy) | Award soul fragment item. | Economy |
| [`/lc admin soul <player> <amount>`](Admin-Commands-Economy) | Award soul item. | Economy |
| [`/lc admin give <player>`](Admin-Commands-Items) | Give LevelCraft admin starter/test kit (check source). | Items |
| [`/lc admin reset <player>`](Admin-Commands-Progression) | Reset player data; irreversible without backup. | Progression |
| [`/lc admin set <player> <skill\|all> <level>`](Admin-Commands-Progression) | Set skill level. | Progression |
| [`/lc admin core <player> <core\|all> [amount]`](Admin-Commands-Equipment) | Give Forge Cores. | Equipment |
| [`/lc admin item ...`](Admin-Commands-Equipment) | Inspect/convert/alter item metadata using item editor. | Equipment |

### Source availability note

Unlike Bukkit root commands, individual `/lc admin` branches can be delegated to a separate manager (NPC, boss, corruption). Some functions have further arguments accepted by those managers. The [technical class reference](Java-Source-Index) lists these classes.

[Permission nodes](Permissions-Reference) · [Player commands](Player-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
