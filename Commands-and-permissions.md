Everything goes through one command, `/mobosses`. It also answers to `/mb` and `/moboss`, and suggests every argument.

## For players

| Command | Permission | What it does |
|---|---|---|
| `/mobosses` | `mobosses.use` | Opens the menu: your card, the best hunters, the bosses by class, your bestiary, your language, and a button to start over |
| `/mobosses info [player]` | `mobosses.use` | Your level, rank, experience, kills, survival bonus, and the time until a boss may spawn near you. Another player’s needs `mobosses.info.others` |
| `/mobosses top` | `mobosses.use` | The best hunters |
| `/mobosses language [code \| auto]` | `mobosses.use` | Sets the language Mo’Bosses speaks to you, like `ru` or `pt`. `auto` hands the choice back to the plugin. Alone, it opens the language picker |
| `/mobosses reset [confirm \| player]` | `mobosses.reset` | Starts you over: wipes your level, experience, and kills, after `confirm`. Spawn and reward cooldowns stay. Another player’s, at once, needs `mobosses.reset.others` |

## For admins

| Command | Permission | What it does |
|---|---|---|
| `/mobosses reload` | `mobosses.reload` | Reloads every config and language file, and bosses keep going |
| `/mobosses spawn <entity> <level> <class> [x y z [world]] [options]` | `mobosses.spawn` | Spawns a boss two blocks ahead of you, or at the coordinates, which the console must give. Options come after the class, in any order: `abilities=shockwave,whirlwind` leaves the boss only those, whatever its level, `abilities=none` none at all, and `count=5` spawns five, up to 20 |
| `/mobosses killall` | `mobosses.killall` | Removes every boss in loaded chunks, without loot or experience |

With `mobosses.bosses`, the menu also lists the bosses in loaded chunks, nearest first. A click shows a boss’s details in the chat, Shift and a click takes you to it, and a right click, confirmed once, removes it without loot. While the list is open, each boss’s health, place, and fighters refresh every second. With `mobosses.reload` and `mobosses.killall`, the menu adds reload and remove-all buttons.

With `mobosses.spawn`, the menu adds a button to spawn a boss: on Paper since 2.19.0, on Fabric and NeoForge since 2.20.0. You pick the mob, then its class, then its level, a digit at a time with an arrow over each digit for one more and one under it for one less. Last comes the place: a grid of chunks around you, north at the top, with your head in the middle. Your head spawns the boss right on you. Any other chunk spawns it at that chunk’s safest spot at your height, on solid ground with room overhead and nothing that burns or pricks.

Abilities’ names for `abilities=` are their keys in `abilities.yml`, like `fire_ring` or `meteor_shower`, plus `enrage` and `phase_two`. Tab completion lists them all. A boss keeps its list across restarts.

## Permissions

| Permission | Who has it | What it allows |
|---|---|---|
| `mobosses.use` | everyone | The menu, `info`, `top`, and `language` |
| `mobosses.reset` | everyone | `reset` for yourself |
| `mobosses.info.others` | operators | `info` on other players |
| `mobosses.reset.others` | operators | `reset` for other players |
| `mobosses.bosses` | operators | The list of bosses in the menu |
| `mobosses.reload` | operators | `reload` |
| `mobosses.spawn` | operators | `spawn`, the menu’s spawn button, and Allay’s spawn tool ([Integrations](Integrations#allay)) |
| `mobosses.killall` | operators | `killall` |
| `mobosses.config` | owners (level 4) | On Fabric and NeoForge: change the server’s settings from the [settings screen](Mods#the-settings-screen) |
| `mobosses.admin` | operators | All of the above |

To take a player’s menu away, deny `mobosses.use` in your permissions plugin.
