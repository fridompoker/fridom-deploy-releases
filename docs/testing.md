# Installing Fridom Deploy v1.0.0

> Get current downloads and installation instructions from [bij7n/fridom-deploy](https://github.com/bij7n/fridom-deploy).

Use an Apple Silicon Mac. The build declares macOS 14 as its minimum; native UI
checks ran on macOS 27.2.1, and macOS 14 compatibility remains unverified. See the
[release notes](releases/v1.0.0.md) for the upstream availability warning.
Fridom Deploy prepares an app on your Mac before transferring the reviewed
release to your own VPS. Start with a small app you can redeploy and a fresh
supported server.

## Requirements

- At least 16 GiB installed RAM and 50 GiB free space on each relevant app/cache/
  temporary volume. The isolated builder uses two CPUs, 8 GiB RAM and a 40 GiB disk.
- Apple's Command Line Tools so the system Python and Git are available. The app
  uses system OpenSSH; it does not require Bun, Node, Docker Desktop or a
  separately installed Lima to run the packaged application.
- Rosetta for Linux `amd64` build/startup checks in the Apple virtualization VM.
- Power and internet connectivity during preparation and transfer. Initial
  runtimes, image layers and application dependencies need network access.
- A fresh Ubuntu 26.04 `amd64` VPS, SSH address/port and an authorized password or
  SSH key. Review the host fingerprint with your provider before accepting it.

## Download and open

1. Open the [public release](https://github.com/fridompoker/fridom-deploy-releases/releases/tag/v1.0.0)
   and download `Fridom-Deploy-v1.0.0-macos-arm64.zip`, `SHA256SUMS` and
   `manifest.json`. The automatic source archive contains documentation only.
2. Compare the checksum. From the download folder, `shasum -a 256 -c SHA256SUMS`
   checks the ZIP and manifest. This verifies their bytes against the published
   checksums, not a Developer ID identity.
3. Extract the ZIP and move **Fridom Deploy.app** to Applications. Keep its
   included guides and notices with the downloaded archive.
4. Open the app through Finder. The release is ad-hoc signed and unnotarized. If
   you trust that exact download and macOS offers it, use **System Settings →
   Privacy & Security → Open Anyway**. Do not disable Gatekeeper or remove
   quarantine globally. If there is no supported opening action, report the
   exact dialog and stop.
5. Bring the app window to the foreground before opening protected editors.
   Handle any current macOS Keychain prompt yourself. Never send passwords or
   one-time codes in an issue report.

The application identity remains `com.fridom.deploy`. Updating retains the
existing profile. Keep saved credentials, settings and operation history; do not
delete them to work around an error. A separate macOS user account provides an
isolated first-run test. The package contains no saved server connections,
application database or protected values. Its signed build receipt can contain
development paths retained as provenance.

## First deployment

Follow the [getting-started guide](getting-started.md) or use **Help → Fridom
Deploy Help** inside the app. Source selection, preparation, server setup and
deployment are separate boundaries. No AI is a complete ordinary workflow.

Review the exact target, exposure, app artifacts, data effects and recovery
limits before choosing Deploy. A successful HTTP startup/readiness check proves
that endpoint responded; it does not verify authentication, payments, email,
external integrations or complete host security. Exercise your app's real
behavior after deployment.

If a connection is interrupted, reopen the saved project and reconnect to the
same operation. A lost SSH connection does not establish failure or cancellation.
Do not create replacement operations or manually delete app state to guess what
happened. Cleanup/removal actions have their own explicit reviewed scope.

## Current limits

The supported baseline is general HTTP apps through supported Railpack builds,
reviewed Dockerfiles and the static-site template. Prior normal-app observations
cover individual Node, Go, static and Dockerfile examples; those observations do
not establish compatibility with every framework.

Intel, clean-Mac acceptance, automatic updates, broad local-model accuracy,
arbitrary existing-server adoption and raw terminal streaming are unverified or
outside scope. Managed PostgreSQL is a bounded adapter; generic data migrations,
backup/restore and data deletion are not included. Optional model downloads are
explicit, local inference sees metadata rather than protected values, and model
output cannot authorize a deployment.

See [release notes](releases/v1.0.0.md) for the shipped scope. Automated/native
fixtures are distinct from live app/VPS acceptance.

## Support

[Report a problem](https://github.com/fridompoker/fridom-deploy-releases/issues/new?template=bug-report.md)
with the release tag, ZIP checksum, macOS/chip/RAM, visible phase and finite error
code. Include a short reproduction and redacted screenshots. Never post `.env`
files, keys, tokens, app databases, Keychain exports or unreviewed raw logs.
