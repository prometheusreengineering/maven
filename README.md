# maven

Prometheus Reengineering's Maven repository, served at
[maven.prometheusreengineer.ing](https://maven.prometheusreengineer.ing/) through GitHub Pages. The page there lists
every artifact and version.

[![Discord](https://img.shields.io/discord/1197794960985043034?style=for-the-badge&label=Discord&color=rgb(88%2C%20101%2C%20242)%20)](https://discord.gg/BFDWmPfmXg)

| Artifact | Project |
|---|---|
| `ing.prometheusreengineer.minecraft:minecraft-lib` | [minecraft-lib](https://github.com/prometheusreengineering/minecraft-lib): what every Prometheus patch shares |
| `ing.prometheusreengineer:jsonproxy` | [jsonproxy](https://github.com/prometheusreengineering/jsonproxy): a loopback reverse proxy that rewrites JSON bodies |
| `ing.prometheusreengineer.verity:verity-api` | [verity](https://github.com/prometheusreengineering/verity): the hook a mod reports its checks through |

Every release is also on [GitHub Packages](https://github.com/orgs/prometheusreengineering/packages), which needs a
GitHub token to read; this repository doesn't.

## Using it

Maven:

```xml
<repositories>
    <repository>
        <id>prometheus</id>
        <url>https://maven.prometheusreengineer.ing/</url>
    </repository>
</repositories>
```

Gradle (Kotlin DSL):

```kotlin
repositories {
    maven("https://maven.prometheusreengineer.ing/")
}
```

Then depend on an artifact as usual, e.g. `ing.prometheusreengineer:jsonproxy:2.0.2`. Each project's README says which
version to use.

## How releases get here

Nothing is committed by hand. Pushing a `v*.*.*` tag in minecraft-lib, jsonproxy or verity runs that project's
`release.yml`, which builds and tests the version, deploys it into a checkout of this repository (POM, jar, sources,
javadoc and checksums) and pushes one `chore(deploy): <group>:<artifact>:<version>` commit with the
`MAVEN_REPO_DEPLOY_KEY` deploy key. GitHub Pages then serves it; `.nojekyll` makes it serve the files as they are.

Don't change a released version: release a new one.

## Disclaimer

This project is intended for educational purposes only. We are not responsible for any damage caused by this project.

Prometheus is not affiliated with or endorsed by Mojang, Microsoft, or any client or mod its patches target, or their
developers.

## License

Each artifact is under its own project's licence: AGPL-3.0-or-later © Prometheus Reengineering.
