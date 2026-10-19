A release goes to GitHub, Modrinth (`mobosses`), and Hangar (`MairwunNx/MoBosses`) from one workflow. Nothing in the repository holds the version; the workflow takes it as input.

## Steps

1. Write the notes. Add a `## X.Y.Z` section to `CHANGELOG.md`, written for server owners, and push it. Patch for fixes, minor for features, major for breaking changes.
2. Run the “Release” workflow:

   ```shell
   gh workflow run release.yml -R MairwunNx/mobosses -f version=X.Y.Z -f modrinth=true -f hangar=true
   ```

   Its `changelog` field overrides the `CHANGELOG.md` section; one of the two must be there.
3. Watch it: `gh run watch`.
4. Check every place: the GitHub release, Modrinth’s versions, and Hangar’s versions page.

## What the workflow does

1. Builds and tests with `-PreleaseVersion=X.Y.Z`.
2. Tags `vX.Y.Z` and attaches `mobosses-X.Y.Z.jar` and a version-less `mobosses.jar` to a GitHub release, so `releases/latest/download/mobosses.jar` always fetches the newest.
3. With `modrinth`, uploads the jar to Modrinth and syncs `MODRINTH.md` as the project’s description. It needs the `MODRINTH_TOKEN` secret.
4. With `hangar`, publishes to Hangar with the `HANGAR_TOKEN` secret. The jar is over Hangar’s 15 MB limit, so Hangar gets a link to the GitHub release jar. Hangar doesn’t sync its page from `MODRINTH.md`; edit it on the site after a big change.
5. With `moonlands` (on by default), starts Moonlands’ shipping workflow with the `FAMILY_ACTIONS_TOKEN` secret, which puts the jar on the server.

## When something fails

Never delete or re-tag a published release. If GitHub succeeded and Modrinth didn’t, fix the build and finish the upload locally:

```shell
./gradlew modrinth -PreleaseVersion=X.Y.Z -PchangelogFile=notes.md --no-configuration-cache
```

Then fix the workflow for next time.
