This page covers the stack, the tests, how to check a change on a real server, and how AI takes part.

## Stack

- Kotlin and Gradle Kotlin DSL, on JDK 25
- Paper API 26.3 and Adventure MiniMessage
- kotlinx-serialization with kaml for the configs
- Exposed and HikariCP over SQLite, MySQL, MariaDB, or PostgreSQL
- MaxMind DB reader for the country database
- Optional, `compileOnly`: PlaceholderAPI, Plan, MiniPlaceholders, GriefPrevention, WorldGuard, CoreProtect (API 10 or newer), WorldAPI’s expansion API (`com.mairwunnx:worldapi-expansion`), and Allay’s (`chat.allay:allay-expansion`)
- For the mods: Fabric Loom and Fabric API, NeoForge through ModDevGradle, and NeoForm’s Minecraft for `modcore`

## Tests

There is no MockBukkit for Paper 26.3, so the tests cover the pure parts:

- the formulas: the curves against numbers from the 1.12.0 jar, and the 2.1 progression on its own;
- the bundled files and the language files (`ResourcesTest`);
- 1.x files, which must keep loading;
- the language resolver and the codec;
- the SQLite store with a 1.x schema.

`./gradlew build` runs them all: the ones that need Bukkit’s types in `paper/src/test`, the rest in `core/src/test`.

## Check a change on a real server

1. Build: `./gradlew build`.
2. Start a real Paper with the jar and the optional plugins, run a few commands, and stop it. The script fails on any error about the plugin:

   ```shell
   python3 -I .claude/scripts/paper_smoke.py --game 26.3 --plugin paper/build/libs/mobosses-paper-dev.jar \
     --modrinth placeholderapi --modrinth plan \
     --jar https://cdn.modrinth.com/data/HQyibRsN/versions/N2WfJ0ll/MiniPlaceholders-Paper-3.2.0.jar \
     --modrinth griefprevention --modrinth worldedit --modrinth worldguard \
     --jar https://github.com/allay-ai/minecraft/releases/download/v6.18.0/allay-spigot-6.18.0.jar \
     --jar https://github.com/MairwunNx/minecraft-worldapi/releases/download/v4.2.0/worldapi-paper-4.2.0.jar \
     --command "forceload add 0 0" --command "mobosses spawn zombie 30 epic 0 -60 4 world" \
     --command "mobosses reload" --command "mobosses killall" \
     --expect "protection: GriefPrevention, WorldGuard" --expect "Bosses removed: 1" \
     --expect "Plan found" --expect "MiniPlaceholders found" \
     --expect "Expansion Mo’Bosses .* is on: 4 tools" --expect "WorldAPI found" \
     --ignore "Plan\] Failed to enable geolocation"
   ```

   The console must give coordinates to `spawn`; a flat world’s ground is at y -60. Pass `--dir` to keep the folder and run it again: bosses spawned in the first run must come back in the second.
3. For CoreProtect logging, build CoreProtect’s `master` with `-Dproject.branch=development` until a release supports 26.3.
4. Natural spawns, fights, abilities, boss bars, names over mobs, and loot need a game client: a player has to stand near the mobs and hit them. So do Allay’s tools, which run when a player asks Allay.
5. The mods’ frames, on a dedicated server each:

   ```shell
   python3 -I .claude/scripts/fabric_smoke.py --game 26.3 --mod fabric/build/libs/mobosses-fabric-dev.jar --modrinth fabric-api --expect "Mo’Bosses dev for Fabric loaded"
   python3 -I .claude/scripts/neoforge_smoke.py --game 26.3 --mod neoforge/build/libs/mobosses-neoforge-dev.jar --expect "Mo’Bosses dev for NeoForge loaded"
   ```

   A singleplayer or LAN world needs a game window: `./gradlew :fabric:runClient` or `./gradlew :neoforge:runClient`.

## Keeping it current

Every Monday the “Autopilot” workflow runs Claude in GitHub Actions: it updates the dependencies and the game version (`/update-deps` and `/update-minecraft` in `.claude/skills/`), fixes what breaks, pushes, and releases when what the plugin ships changed. It needs the `CLAUDE_CODE_OAUTH_TOKEN` secret.

## AI involvement

AI wrote parts of the documentation and the code: the configuration models and serializers at first, then the 2.0 rewrite with languages by IP, protection plugins, and CoreProtect, and the translations. The formulas, classes, and balance are mine. AI also writes the commit messages from the changes.

Next: [Releasing](Releasing)
