# CLAUDE.md

Prometheus Reengineering's Maven repository, served by GitHub Pages from `main` at maven.prometheusreengineer.ing. Read
[README.md](README.md) for what it holds and how releases get here, and [CONTRIBUTING.md](CONTRIBUTING.md) for the
rules and the project's AI policy.

## Layout

- `ing/`: the artifacts, in Maven's own layout, each file with its checksums. Only the `release.yml` of minecraft-lib,
  jsonproxy and verity writes here, one `chore(deploy): <group>:<artifact>:<version>` commit per release, with the
  `MAVEN_REPO_DEPLOY_KEY` deploy key. Never edit, move or remove a released version: every patch's build, and anyone
  else's, downloads from here.
- `index.html`: the page. It reads the repository's files and each artifact's `maven-metadata.xml` and POM in the
  browser, so it needs no update per release. An artifact's text comes from its POM's `<description>`.
- `CNAME`: the domain. Without it GitHub Pages stops answering at maven.prometheusreengineer.ing.
- `.nojekyll`: has Pages serve the files as they are.

There is no CI here: a push to `main` is live within minutes.
