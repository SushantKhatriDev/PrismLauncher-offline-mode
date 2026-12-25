<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo-darkmode.svg">
  <source media="(prefers-color-scheme: light)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo.svg">
  <img alt="Prism Launcher" src="/program_info/org.prismlauncher.PrismLauncher.logo.svg" width="40%">
</picture>
</p>

<p align="center">
  <strong>Prism Launcher (Offline Mode)</strong> — a modified fork of Prism Launcher enabling offline accounts without requiring Microsoft authentication.<br />
  <br />This project is an independent fork and is <b>not</b> affiliated with or endorsed by <b>Prism Launcher</b> (<a href="https://prismlauncher.org">prismlauncher.org</a>) or the <b>MultiMC Launcher</b>.
</p>

> **Note:** Intended for offline/local play and regions with limited connectivity or access. Do not use official Microsoft/Mojang accounts on modified clients or join official servers in violation of Minecraft's Terms of Service.

## Upstream Version & Sync Status

- **Official Prism Launcher Latest Release:** `12.0.0` (tag `12.0.0`, commit `9e44e92`, [PrismLauncher 12.0.0 Release](https://github.com/PrismLauncher/PrismLauncher/releases/tag/12.0.0))
- **This Fork's Version Line:** `12.0.0` — based on the `12.0.0` release line (not tracking newer `develop` commits ahead of `12.0.0`)

## Fork Changes & Updater Configuration

- **Offline Mode Support:** Enables creating and launching with offline accounts without requiring Microsoft authentication.
- **In-App Updater Repository (`CMakeLists.txt`):** `Launcher_UPDATER_GITHUB_REPO` is set to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode` so Linux and Windows builds check releases from this fork rather than upstream `PrismLauncher/PrismLauncher` (paired with `Launcher_BUILD_ARTIFACT` populated via `CMakePresets.json` and `ARTIFACT_NAME` in CI).
- **Bug Tracker URL (`CMakeLists.txt`):** `Launcher_BUG_TRACKER_URL` points to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/issues`.
- **Published Releases (`.github/workflows/release.yml`):** `draft` is set to `false` in the release workflow so tagged releases publish directly instead of remaining hidden as drafts.

## Updating for Future Upstream Releases & Maintainer Guide

See [AGENT.md](AGENT.md) for the full maintainer and AI agent guide. In short, when a new official Prism Launcher release comes out:

1. Add `upstream` (`https://github.com/PrismLauncher/PrismLauncher.git`), fetch tags (`git fetch upstream --tags`), and check out the new upstream release tag.
2. Create a branch from that tag, re-apply the offline-mode changes, `CMakeLists.txt` updater/bug-tracker settings, and `.github/workflows/release.yml` changes, and update version notes in `README.md` and `AGENT.md`.
3. Force-push your branch to `origin/main`, create and push the matching release tag to `origin`, and check **Actions** and the [Releases Page](https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/releases).

## Downloads

Prebuilt binaries for Linux, Windows, and macOS are published on the [Releases Page](https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/releases).

## Building from Source

If you want to compile from source yourself, follow the upstream [Prism Launcher build instructions](https://prismlauncher.org/wiki/development/build-instructions).

## Forking, Redistribution & API Keys

You are free to fork, modify, and redistribute this project under the terms of the [GPL-3.0-only](LICENSE) license.

If you distribute custom builds, check `CMakeLists.txt` regarding upstream API keys and terms:
- [Microsoft Identity Platform Terms of Use](https://docs.microsoft.com/en-us/legal/microsoft-identity-platform/terms-of-use)
- [CurseForge 3rd Party API Terms and Conditions](https://support.curseforge.com/en/support/solutions/articles/9000207405-curse-forge-3rd-party-api-terms-and-conditions)

## License [![License](https://img.shields.io/github/license/SushantKhatriDev/PrismLauncher-offline-mode?label=License&logo=gnu&color=C4282D)](LICENSE)

- All launcher code is licensed under **GPL-3.0-only** ([LICENSE](LICENSE)).
The logo and related visual assets are licensed under **CC BY-SA 4.0**.
