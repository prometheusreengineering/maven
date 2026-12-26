# Contributing

Want help contributing? Join the [Discord](https://discord.gg/BFDWmPfmXg)!

This repository only serves released artifacts. A problem with one of them goes to its own project:
[minecraft-lib](https://github.com/prometheusreengineering/minecraft-lib),
[jsonproxy](https://github.com/prometheusreengineering/jsonproxy) or
[verity](https://github.com/prometheusreengineering/verity).

Please use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) in your pull request titles.

## Code Contributions

What can change here is the page, `index.html`, and the docs. The page is one file with no build step and no
dependencies. It lists what the repository holds when it's opened, so a new release needs no change to it. To try a
change, serve the folder (`python -m http.server`) and open it.

### Rules

- **Never add, change or remove anything under `ing/` by hand.** Each project's `release.yml` deploys there.
- **A released version never changes.** Builds everywhere have its checksums, so fix a mistake with a new version.

[CLAUDE.md](CLAUDE.md) has the layout.

### AI

The use of AI-generated code is allowed so long as
 - It is used alongside human-generated code (fully vibe-coded PRs are not allowed)
 - You are the one creating and discussing the PR. We do not want to talk to your agent.
 - You are able to explain the code your agent has written as if you wrote it.
