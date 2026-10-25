Everything goes through one command, `/mobosses`. It also answers to `/mb` and `/moboss`, and suggests every argument.

## For players

| Command | Permission | What it does |
|---|---|---|
| `/mobosses` | `mobosses.use` | Opens the menu: your card, the best hunters, the bosses by class, your bestiary, your language, and a button to start over |
| `/mobosses info [player]` | `mobosses.use` | Your level, rank, experience, kills, survival bonus, and the time until a boss may spawn near you. Another player’s needs `mobosses.info.others` |
| `/mobosses top` | `mobosses.use` | The best hunters |
| `/mobosses language [code \| auto]` | `mobosses.use` | Sets the language Mo’Bosses speaks to you, like `ru` or `pt`; `auto` hands the choice back to the plugin. Alone, it opens the language picker |
| `/mobosses reset [confirm \| player]` | `mobosses.reset` | Starts you over: wipes your level, experience, and kills, after `confirm`. Spawn and reward cooldowns stay. Another player’s, at once, needs `mobosses.reset.others` |

## For admins

| Command | Permission | What it does |
|---|---|---|
| `/mobosses reload` | `mobosses.reload` | Reloads every config and language file; bosses keep going |
| `/mobosses spawn <entity> <level> <class> [x y z [world]]` | `mobosses.spawn` | Spawns a boss two blocks ahead of you, or at the coordinates, which the console must give |
| `/mobosses killall` | `mobosses.killall` | Removes every boss in loaded chunks, without loot or experience |

With `mobosses.bosses`, the menu also lists the bosses in loaded chunks, nearest first. A click shows a boss’s details in the chat, Shift and a click takes you to it, and a right click, confirmed once, removes it without loot. With `mobosses.reload` and `mobosses.killall`, the menu adds reload and remove-all buttons.

## Permissions

| Permission | Who has it | What it allows |
|---|---|---|
| `mobosses.use` | everyone | The menu, `info`, `top`, and `language` |
| `mobosses.reset` | everyone | `reset` for yourself |
| `mobosses.info.others` | operators | `info` on other players |
| `mobosses.reset.others` | operators | `reset` for other players |
| `mobosses.bosses` | operators | The list of bosses in the menu |
| `mobosses.reload` | operators | `reload` |
| `mobosses.spawn` | operators | `spawn` |
| `mobosses.killall` | operators | `killall` |
| `mobosses.config` | owners (level 4) | On Fabric and NeoForge: change the server’s settings from the [settings screen](Mods#the-settings-screen) |
| `mobosses.admin` | operators | All of the above |

To take a player’s menu away, deny `mobosses.use` in your permissions plugin.
