# gm-actions

Ready-made GitHub workflows for game studios on [GreenMind Publishing](https://publishing.greenmindmedia.com). They test your game, package it and send it to Steam, so your own workflow file can stay short enough to read before your coffee cools.

> **Not usable yet.** These need a version of `@greenmind/cli` newer than 2026.12.48, which isn't out yet. There's no tagged version of this repo until they've run on a real game, and inputs may change before then.

| Workflow | What it does |
| --- | --- |
| [`test.yml`](.github/workflows/test.yml) | Runs your `gm test` scenarios, split over several machines if you like |
| [`test-unreal.yml`](.github/workflows/test-unreal.yml) | Runs Unreal's own automation tests |
| [`release-steam.yml`](.github/workflows/release-steam.yml) | Packages an Unreal game, records the build and uploads it to Steam |

The results show up on your environment's **Tests** and **Builds** pages.

## Before you start

- **Let your repository in.** The workflows sign in with GitHub's own identity token, so there's no key to store. Add a trust rule for your repository with `gm pub ci trust add`, giving it `edit_config` on the environment. For a release that runs in a GitHub environment, name that one with `--environment`.
- **Pick a machine.** `runs-on` takes JSON. Use a GitHub runner, such as `'"ubuntu-latest"'`, or a pool of your own machines, such as `'["self-hosted", "gm-build"]'`.
- **Have Git for Windows on your Windows machines.** The steps run in its Bash.

## Test on every pull request

```yaml
name: Tests
on: pull_request

permissions:
  contents: read
  id-token: write

jobs:
  scenarios:
    uses: GreenMind-Software/gm-actions/.github/workflows/test.yml@main
    with:
      runs-on: '["self-hosted", "gm-build"]'
      scenarios: tests/scenarios
      org: my-studio
      env: mygame_test
```

GitHub gives pull requests from forks no identity token, so they can't upload results.

## Release to Steam

```yaml
name: Release
on:
  workflow_dispatch:
    inputs:
      version:
        required: true

permissions:
  contents: read
  id-token: write

jobs:
  steam:
    uses: GreenMind-Software/gm-actions/.github/workflows/release-steam.yml@main
    with:
      runs-on: '["self-hosted", "gm-build"]'
      version: ${{ inputs.version }}
      platforms: windows linux
      branch: beta
      environment: steam
      org: my-studio
      env: mygame_production
```

Give the GitHub environment (`steam` above) required reviewers, and a person approves each release before it starts. `gm-release.config.ts` in your repository names your project and your Steam depots.

SteamCMD uses the login saved on the machine. If there isn't one, pass the `STEAM_PASSWORD` and `STEAM_SHARED_SECRET` secrets. Steam only lets a person set the default branch live, so that last button is yours.

macOS packaging isn't supported yet.
