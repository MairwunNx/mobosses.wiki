Mo’Bosses keeps players’ builds safe from bosses. It works with GriefPrevention and WorldGuard when they run, and logs every block a boss changes to CoreProtect. On Fabric and NeoForge it keeps out of the claims of Flan, Open Parties and Claims, and the mods behind Common Protection API, with the same two rules under `protection.claims`. With none of them, everything is allowed.

Each rule has its own switch under `protection` in `config.yml`, and all are on by default.

## GriefPrevention

With [GriefPrevention](https://modrinth.com/plugin/griefprevention) installed:

- No boss spawns naturally inside a claim (`protection.griefprevention.no_bosses_in_claims`).
- No ability breaks, places, or ignites blocks there (`no_block_abilities_in_claims`).
- Bosses may still walk in and fight, as vanilla mobs do.

Nothing to set up: install GriefPrevention, restart, and look for `protection: GriefPrevention` in the log.

## WorldGuard

With [WorldGuard](https://modrinth.com/plugin/worldguard) installed, Mo’Bosses adds two flags of its own and follows two of WorldGuard’s.

| Flag | What it controls |
|---|---|
| `mobosses-spawn` | Whether bosses spawn naturally in the region |
| `mobosses-abilities` | Whether abilities change blocks in the region |
| `mob-spawning` | Bosses don’t spawn where it denies mobs |
| `build` | Abilities change blocks only where non-members may build |
| `mob-damage` | Ability damage to players follows it |

Out of the box:

- No boss spawns in a region with owners or members, a player’s plot, unless `mobosses-spawn` allows it there (`no_bosses_in_owned_regions`).
- Regions without owners, like spawn, keep bosses.

Set the flags as any other:

```
/rg flag spawn mobosses-spawn deny
/rg flag arena mobosses-spawn allow
```

## Spawning by command

`/mobosses spawn` ignores protection on purpose, since an admin asked for the boss. Set `protection.admin_spawn_bypass: false` to make it ask too.

## CoreProtect

With [CoreProtect](https://modrinth.com/plugin/coreprotect) installed, every block an ability breaks, places, ignites, or changes goes into its log under `#mobosses`, in the same tick, before the change happens. Blocks bosses and minions blow up or pick up go there too.

1. Look up a boss’s damage:

   ```
   /co lookup u:#mobosses t:1h r:50
   ```

2. Undo it:

   ```
   /co rollback u:#mobosses t:1h r:50
   ```

CoreProtect’s API takes block changes only, so the loot bosses drop stays out of its log. Bosses never open containers. Rename the user with `coreprotect.user`, or turn logging off with `coreprotect.enabled: false`.

Next: [Commands and permissions](Commands-and-permissions)
