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

## Upstream Sync Status

- **Upstream Base:** PrismLauncher `12.0.0` (`develop` / `12.0.0`)
- **Upstream Commit:** `19b7e82232d4993633a6075bd77506efec4cf298` (`Instance dir warnings: change buttons to match text, set icon, simpler text (PrismLauncher#6595)`, Dec 2, 2026)

## Fork Changes & Updater Configuration

- **In-App Updater Repository (`CMakeLists.txt`):** `Launcher_UPDATER_GITHUB_REPO` is set to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode` so Linux and Windows builds check releases from this fork rather than upstream `PrismLauncher/PrismLauncher` (paired with `Launcher_BUILD_ARTIFACT` populated via `CMakePresets.json` and `ARTIFACT_NAME` in CI).
- **Bug Tracker URL (`CMakeLists.txt`):** `Launcher_BUG_TRACKER_URL` points to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/issues`.
- **Published Releases (`.github/workflows/release.yml`):** `draft` is set to `false` in the release workflow so tagged releases publish directly instead of remaining hidden as drafts.

## Downloads

Prebuilt binaries for Linux, Windows, and macOS are published on the [Releases Page](https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/releases).

## Building from Source

If you want to compile from source yourself, follow the upstream [Prism Launcher build instructions](https://prismlauncher.org/wiki/development/build-instructions).

## Forking, Redistribution & API Keys

You are free to fork, modify, and redistribute this project under the terms of the [GPL-3.0-only](LICENSE) license.

If you distribute custom builds, check `CMakeLists.txt` regarding upstream API keys and terms:
- [Microsoft Identity Platform Terms of Use](https://docs.microsoft.com/en-us/legal/microsoft-identity-platform/terms-of-use)
- [CurseForge 3rd Party API Terms and Conditions](https://support.curseforge.com/en/support/solutions/articles/9000207405-curse-forge-3rd-party-api-terms-and-conditions)

## License [![License](https://img.shields.io/github/license/PrismLauncher/PrismLauncher?label=License&logo=gnu&color=C4282D)](LICENSE)

- All launcher code is licensed under **GPL-3.0-only** ([LICENSE](LICENSE)).
The logo and related visual assets are licensed under **CC BY-SA 4.0**.
