# Repository Guide for AI Agents & Maintainers

## Project Overview
- **Repository:** `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode`
- **Purpose:** Modified fork of Prism Launcher enabling offline accounts and offline launching without requiring Microsoft authentication.
- **Current Upstream Base:** Prism Launcher `12.0.0` (tag `12.0.0`, commit `9e44e92`). This fork tracks the `12.0.0` release line rather than newer `develop` commits ahead of `12.0.0`.
- **License:** Launcher code is licensed under **GPL-3.0-only** (`LICENSE`). Logo and visual assets are under **CC BY-SA 4.0**. Keep license/copyright notices intact.

## Fork-Specific Configuration
- **Offline Accounts & Launch:** Offline accounts (`AccountType::Offline`) are treated as valid and allowed to launch without Microsoft login (`AccountList.cpp`, `AccountListPage.cpp`, `LaunchController.cpp`).
- **In-App Updater & Bug Tracker (`CMakeLists.txt`):**
  - `Launcher_UPDATER_GITHUB_REPO` points to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode`.
  - `Launcher_BUG_TRACKER_URL` points to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode/issues`.
- **Release Workflow (`.github/workflows/release.yml`):** `draft` is set to `false` so tagged releases publish directly instead of staying hidden drafts.

## Link & Attribution Rules
- Keep official Prism Launcher links where appropriate (such as the upstream `12.0.0` release reference and `prismlauncher.org` services like meta/wiki/news).
- Point fork release downloads, updater checks, and issue reporting to `https://github.com/SushantKhatriDev/PrismLauncher-offline-mode` (`/releases` and `/issues`).
- The local branch `clean-solo` is maintained as a single commit authored by `SushantKhatriDev` and force-pushed to `origin/main`.

## How to Update When a New Official PrismLauncher Release Comes Out
1. Add and fetch the official remote:
   - `git remote add upstream https://github.com/PrismLauncher/PrismLauncher.git 2>/dev/null || true`
   - `git fetch upstream --tags`
   - `git checkout <NEW_TAG>`
2. Branch off `<NEW_TAG>` (for example `offline-<NEW_TAG>`) and apply/re-verify offline-mode changes, `CMakeLists.txt` updater/bug-tracker settings, `.github/workflows/release.yml`, and `AGENT.md`.
3. Update `README.md` so the official Prism Launcher release and fork version line reflect `<NEW_TAG>`, and verify fork URLs.
4. Push to `origin/main`, create tag `<NEW_TAG>`, and push the tag to trigger GitHub Actions and publish on `/releases`:
   - `git push -u origin offline-<NEW_TAG>:main --force`
   - `git tag <NEW_TAG>`
   - `git push origin <NEW_TAG>`
