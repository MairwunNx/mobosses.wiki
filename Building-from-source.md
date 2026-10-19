You need JDK 25; Gradle downloads it when it’s missing.

## Build the jar

1. Clone the repository:

   ```shell
   git clone https://github.com/MairwunNx/mobosses
   cd mobosses
   ```

2. Build it:

   ```shell
   ./gradlew build
   ```

3. Take `build/libs/mobosses-dev.jar`. Local and CI builds are `dev`; only the “Release” workflow puts a version in, through `-PreleaseVersion` ([Releasing](Releasing)).

`build` runs the tests too. The jar is shaded: its libraries sit under `ru.mairwunnx.mobosses.libs`, so they never clash with other plugins.

## Print the balance

`./gradlew balance` prints the stat curves, experience, and player levels from the real formulas, for the bundled config. To check a server’s own files:

```shell
./gradlew balance --args=path/to/plugins/MoBosses
```

It reads that folder’s `config.yml` and `classes.yml`. Run it after changing a formula or its defaults.

Next: [Architecture](Architecture)
