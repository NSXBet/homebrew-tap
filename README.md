<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="homebrew-tap: Homebrew formulas and casks for NSXBet tools. One full name installs one item, and trusts only that item. For macOS and Linux." width="100%">
</picture>

<p align="center">
  <a href="#install"><b>Install</b></a>&nbsp;·&nbsp;
  <a href="#what-is-in-the-tap"><b>What is in the tap</b></a>&nbsp;·&nbsp;
  <a href="#how-the-formulas-update">How the formulas update</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# homebrew-tap

The [Homebrew](https://brew.sh) tap for NSXBet tools, for people who install and update them with `brew`. Some items download from public releases, and others need access to a private source.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-install-dark.svg">
  <img src=".github/assets/section-install-light.svg" alt="Install: homebrew-tap / one command per item" width="100%">
</picture>

## Install

```sh
brew install nsxbet/tap/tasks
brew install --cask nsxbet/tap/vela-ishtar
```

The first line installs a formula. The second installs a cask. Use the full name: Homebrew then adds the tap and [trusts only that item](https://docs.brew.sh/Tap-Trust).

For a private download, set `HOMEBREW_GITHUB_API_TOKEN` to a GitHub token that can read the source. With the GitHub CLI:

```sh
HOMEBREW_GITHUB_API_TOKEN=$(gh auth token) brew install nsxbet/tap/conduit-agent
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-what-is-in-the-tap-dark.svg">
  <img src=".github/assets/section-what-is-in-the-tap-light.svg" alt="What is in the tap: homebrew-tap / formulas and casks" width="100%">
</picture>

## What is in the tap

These download without a token. Install a formula with `brew install nsxbet/tap/<name>`, and a cask with `--cask`.

| Name | Kind | What it is | Command | Platforms |
| --- | --- | --- | --- | --- |
| `tasks` | formula | [Task tracker CLI](https://github.com/NSXBet/tasks) for durable, git-synced project issues | `tk` | macOS, Linux |
| `tilt-dev` | formula | [Tilt (NSXBet fork)](https://github.com/NSXBet/tilt), latest tagged release | `tilt` | macOS, Linux |
| `tip` | formula | The same fork, nightly build from `master` | `tip` | macOS, Linux |
| `smart-test-runner` | cask | [Select and run only the Go tests a change can affect](https://github.com/NSXBet/go-smart-test-runner) | `smart-test-runner` | macOS, Linux |
| `graphify-test-runner` | cask | Version 0.1.1 of the same tool, under its former name | `graphify-test-runner` | macOS, Linux |
| `vela-ishtar` | cask | [Menu bar AI Hub spend tracker](https://github.com/NSXBet/vela-ishtar) | Vela Ishtar app | macOS |

These have a private source:

| Name | Kind | What it is | Command | Platforms | Token |
| --- | --- | --- | --- | --- | --- |
| `agent-slack` | formula | Slack automation CLI for AI agents | `agent-slack` | macOS | required |
| `conduit-agent` | formula | Conduit agent and `conduitctl` CLI, with a `brew services` entry | `conduit-agent`, `conduitctl` | macOS | required |
| `conduit` | cask | Conduit menu bar app | Conduit app | macOS Ventura or newer | required |
| `aihub` | formula | The AI coding agent built for the terminal | `aihub` | macOS, Linux | not sent |

Know these before you install:

- **`tilt-dev` and Tilt itself are both the `tilt` command.** For the official Tilt, run `brew install tilt`. To switch from it to the fork, run `brew unlink tilt` first. `tip` has its own name and runs beside either one.
- **The pinned `tilt-dev@0.37.7-nsx.1` does not load.** Its class name is not the one Homebrew looks for. Use `tilt-dev`, which has the same version.
- **`aihub` does not install.** It points at a private release and sends no token, so the download answers 404.
- **`agent-slack` has macOS binaries only.** The formula does not stop an install on Linux.
- **`vela-ishtar` is not notarized.** The cask removes the macOS quarantine flag, so Gatekeeper does not check the app. Both test runner casks remove it too.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-how-the-formulas-update-dark.svg">
  <img src=".github/assets/section-how-the-formulas-update-light.svg" alt="How the formulas update: homebrew-tap / tilt-dev and tip" width="100%">
</picture>

## How the formulas update

The `tilt-dev` and `tip` formulas come from this repository. A [scheduled workflow](.github/workflows/update-tilt.yml) runs every 15 minutes and reads the public releases of [NSXBet/tilt](https://github.com/NSXBet/tilt). It writes the formulas from each release's `checksums.txt` and commits what changed. It needs no token for other repositories.

GitHub turns off a scheduled workflow after 60 days without repository activity. Then the formulas stay as they are until a maintainer turns it on again in the Actions tab.

[`update-tilt-formulas.sh`](scripts/update-tilt-formulas.sh) finds the releases, and [`generate-formula.sh`](scripts/generate-formula.sh) renders each formula. Do not edit a file marked `DO NOT EDIT`: the next release overwrites it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: homebrew-tap / no license file" width="100%">
</picture>

## License

This repository has no LICENSE file.
