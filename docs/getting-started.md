# Getting started with Fridom Deploy

> The current illustrated guide is at [bij7n/fridom-deploy](https://github.com/bij7n/fridom-deploy/blob/main/docs/getting-started.md).

Fridom Deploy prepares your app on your Mac and deploys it to your own VPS.
Choose **Help → Fridom Deploy Help** for an offline guide inside the app.

## Your first deployment

1. Choose **File → New Deployment** and select the folder or folders containing
   your apps. Review the apps it finds. Required attention blocks the next step;
   each highlighted item has a repair action.
2. If source changes are needed, open **Source instructions** for the app and
   copy the prompt for your coding agent. Fridom Deploy does not edit your source.
   After your agent finishes, choose **Check again**.
3. Open **Variables** in Settings. The selected local model suggests unresolved
   usage from name and framework metadata. With No AI, private defaults are
   labeled. You can change any suggestion. Enter the values your app requires
   and **Save settings**. Values remain protected on your Mac.
4. Follow the resource recommendation and connect a fresh supported VPS. Enter
   its access details, review its SSH fingerprint and review any server setup.
   You can reuse a saved server connection for later deployments.
5. Choose **Prepare apps**. The app builds an isolated snapshot and checks its
   startup. Your selected source folders remain unchanged.
6. Review the exact target, public access, data and credential effects, jobs and
   recovery limits. Choose **Deploy** only when that release is the one you want.
7. Open the project to follow its saved deployment and use its supported service,
   settings, log and recovery actions. Availability is observed, not continuous
   monitoring or a complete host-security assessment.

## Local models and appearance

The first run offers an optional local model download. Skip means **No AI**.
Open **Fridom Deploy → Local models** at any time to select or remove a model.
Models run on this Mac; protected variable values and server credentials are
never sent to them. Larger reviews use bounded local passes. No cloud model is
used. Scanning, preparation, source instructions and deployment work without AI.

**View → Use System Appearance** follows your Mac's light or dark appearance.
The View menu also offers a persistent light or dark override.

## When something needs attention

- **Incomplete source scan:** choose the app's own folder if the selected folder
  is too large; use the visible **Check again** action after source fixes.
- **Variable needs review:** open Variables from the highlighted item, review
  usage and supply a required value, then save. Public build values can be visible
  in website assets; keep secrets private.
- **Server connection failed:** open the saved server and check the VPS address,
  power and SSH access. Review any changed fingerprint before accepting it.
- **Interrupted deployment:** reopen the saved project or Activity and use
  **Reconnect** for the same operation. Lost SSH does not establish remote
  failure or cancellation. Do not launch a replacement deployment to guess.
- **Local AI unavailable:** inspect the selected model in Local models, choose
  a smaller model or continue with No AI.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| New deployment | ⌘ N |
| Connect server | ⇧ ⌘ N |
| App settings | ⌘ , |
| Local models | ⇧ ⌘ M |
| Projects / Servers / Activity | ⌘ 1 / ⌘ 2 / ⌘ 3 |
| Backups / Connections | ⌘ 4 / ⌘ 5 |
| Help | ⇧ ⌘ H |

Standard macOS Edit and Window commands remain available. Menu navigation does
not bypass a deployment review or start a server operation.

For download and installation details, read the [README](../README.md). For
current changes, see [releases](https://github.com/fridompoker/fridom-deploy-releases/releases).
When [reporting an issue](https://github.com/fridompoker/fridom-deploy-releases/issues), include
your app version, macOS version and failing step. Remove passwords, tokens,
variable values and private server details before posting.
