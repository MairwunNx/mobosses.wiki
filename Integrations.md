Mo’Bosses works with a few popular plugins when they run. None is required, and each one turns on by itself: install it, restart, and the log says what Mo’Bosses found.

## PlaceholderAPI

With [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) installed, scoreboards, tab lists, and chat plugins can show:

| Placeholder | What it shows |
|---|---|
| `%mobosses_level%` | The player’s Mo’Bosses level |
| `%mobosses_xp%` | Their Mo’Bosses experience (`%mobosses_experience%` works too) |
| `%mobosses_kills%` | Bosses they helped kill |

They read only players who are online; anyone else shows 0, or level 1.

In Mo’Bosses’ own messages, write `<papi:name>` to show `%name%` for the player who reads it. Mo’Bosses doesn’t look for `%…%` in your text, so a percent sign stays a percent sign.

## MiniPlaceholders

Every message is [MiniMessage](https://docs.advntr.dev/minimessage/format). With [MiniPlaceholders](https://modrinth.com/plugin/miniplaceholders) installed, messages take its tags as they are, for the player who reads them, like `<luckperms_prefix>`. Mo’Bosses adds three tags of its own for TAB and other plugins, each about the player they’re shown for:

| Tag | What it shows |
|---|---|
| `<mobosses_level>` | The player’s Mo’Bosses level |
| `<mobosses_xp>` | Their Mo’Bosses experience |
| `<mobosses_kills>` | Bosses they helped kill |

## Plan

With [Plan](https://modrinth.com/plugin/plan) installed, Mo’Bosses adds its section to Plan’s pages:

- A player’s “Plugins” tab shows their level, experience, and kills. The level is also a column in the players table.
- The server’s “Plugins Overview” shows the bosses alive, spawned, and killed, a table of the best hunters, and tables of bosses by class and by type.

Plan keeps the last values while a player is away.

## WorldAPI

With [WorldAPI](https://modrinth.com/plugin/worldapi) 3.4.0 or newer installed, Mo’Bosses shares its data for a site or a bot, under WorldAPI’s `/extensions/mobosses`. Mo’Bosses keeps the data; WorldAPI reads it on request.

It shares through WorldAPI’s [expansion API](https://github.com/MairwunNx/minecraft-worldapi/wiki/Expansions). With an older WorldAPI the log says `WorldAPI is too old for Mo’Bosses' data`, and the rest of Mo’Bosses works as usual.

| Resource | What it returns |
|---|---|
| `hunters?limit=10` | The best hunters by level, with kills and experience (1 to 50) |
| `players/{player}` | A player’s card, by UUID or name: level, experience, kills, and rank |
| `players/{player}/bestiary` | Kills and best level by boss type and class |
| `leaderboards/{kills\|level\|experience}?limit=10` | Players ranked the way WorldAPI ranks its own boards (1 to 500) |
| `stats` | Bosses alive now, spawned, and killed, in all and by type and class |
| `bosses` | The bosses alive in loaded chunks, with health and coordinates; needs a token |

Everything but `bosses` is public. Events arrive on WorldAPI’s WebSocket as `ext.mobosses.<event>`:

| Event | When | In WorldAPI’s history |
|---|---|---|
| `boss.killed` | Players killed a boss: its type, class, level, and each player’s share | yes |
| `player.level_up` | A player reached a new Mo’Bosses level | yes |
| `player.achievement` | A player earned an achievement | yes |
| `full_moon` | A full moon rose | yes |
| `player.died_to_boss` | A boss killed a player, and what progress it burned | no |
| `boss.phase_two` | A boss entered its second phase | no |

WorldAPI’s own docs explain tokens and its `extensions.private` setting, which can close any of this.

## Protection and logging

GriefPrevention, WorldGuard, and CoreProtect have a page of their own: [Claims and protection](Claims-and-protection).
