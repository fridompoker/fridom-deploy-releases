# Fridom Deploy

> **Fridom Deploy has a new home:** [bij7n/fridom-deploy](https://github.com/bij7n/fridom-deploy). Find the latest downloads, screenshots and getting-started guide there.

A macOS workspace for preparing, deploying and operating apps on your own VPS.
Choose your app folders, review the detected apps and settings, connect a server,
prepare an isolated build, then confirm the exact release.

**[Download the latest release](https://github.com/fridompoker/fridom-deploy-releases/releases/latest)**

Download the `Fridom-Deploy-v1.0.0-macos-arm64.zip` app asset, `SHA256SUMS` and
`manifest.json`. GitHub's automatic “Source code” archives contain this public
documentation repository, not the app or its source code.

## Install and start

Read the [installation guide](docs/testing.md), then follow
[your first deployment](docs/getting-started.md). The app also contains an offline
guide under **Help → Fridom Deploy Help**.

This Apple Silicon build declares macOS 14 as its minimum. Native UI checks ran
on macOS 27.2.1; macOS 14 compatibility remains unverified. Local
preparation requires Apple's Command Line Tools/Python, Rosetta, at least
**16 GiB RAM** and **50 GiB available storage** on each relevant volume.
Internet access is required for initial runtimes, optional model downloads and
application dependencies. Start with a fresh supported Ubuntu `amd64` VPS.

The app is **ad-hoc signed and not notarized**. After checking the downloaded
checksum, use Apple's normal **System Settings → Privacy & Security → Open
Anyway** flow if macOS offers it for a trusted copy. Do not disable Gatekeeper.
Developer ID identity, notarization and clean-Mac acceptance are not claimed.

## What's included

- System-aware light and dark appearance, consistent controls and visual steps.
- Visible required-attention actions that block progress until resolved.
- Protected variables with editable local-AI usage suggestions and labeled No AI
  defaults. Local models are optional; the ordinary workflow works without AI.
- Read-only source analysis and copyable instructions for your own coding agent,
  with a fresh **Check again** action after source changes.
- Saved servers/projects, reviewed deployment effects, durable operation identity,
  recorded stages and bounded redacted service logs.
- Useful macOS menus and offline Help.

See [v1.0.0 release notes](docs/releases/v1.0.0.md) for exact prerequisites,
supported behavior and remaining acceptance limits. Arbitrary existing-server
adoption, raw build/SSH terminal streaming, automatic app updates and broad
framework/model compatibility are not claimed. Managed PostgreSQL is a bounded
adapter; general migrations, data backups/restores and data deletion remain
outside its current scope.

## Help and reports

Use the app's Help menu or [report an issue](https://github.com/fridompoker/fridom-deploy-releases/issues/new?template=bug-report.md).
Include the app version, downloaded ZIP checksum, macOS/chip, visible step and
finite error code. Share redacted screenshots only. Never attach environment
files, credentials, private keys, application databases or unreviewed raw logs.

This repository contains public downloads, guides and support issues only.
Application source and its development history remain private. The asset
manifest records the maintainer-selected source commit and hashes the retained
signed build receipt; a tag in this repository identifies public release
materials. Publishing a download does not grant an open-source project license.
[Third-party notices](THIRD_PARTY_NOTICES.md) and their upstream license texts are
included with the app; those components retain their own terms.
