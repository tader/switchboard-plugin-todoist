# Todoist

Tasks and projects in Todoist.

Maintained independently from [Switchboard](https://github.com/tader/switchboard).

## Installation

Open **Plugins → Community** in Switchboard and install **Todoist**. Alternatively use **Install from GitHub** with repository `tader/switchboard-plugin-todoist` and path `plugins/todoist`. Review the dependency preview and apply it.

Use Switchboard 0.26.0 or later for isolated host APIs. Review the listed destinations before approval. There are no plugin dependencies.

## Existing installations

Re-enter OAuth settings and create new connections after upgrading. Replace references to the old connections in saved calls and integrations. Revoke unused tokens at the provider.

A personal API token works without an OAuth app. For OAuth, register the Switchboard callback URL with the Todoist app and save its client ID and client secret in plugin settings. Under Advanced, use data:read for read-only access. The default scopes also allow editing and deleting tasks.

Switchboard sends API requests only to api.todoist.com under /api/v1. Include that prefix in relative paths. OAuth uses todoist.com without PKCE. The API reference comes from developer.todoist.com. Disconnecting removes local access. Revoke the app separately in Todoist.

## Development

Use Node.js 24 and run `npm ci` and `npm run check`. The active entry point is `isolated.ts`. Switchboard reads the API and sign-in rules from `plugin.json`.

Keep `plugin.json` and `package.json` versions in sync. Commit version changes before tagging a release; `gh release create` does not bump versions. Switchboard follows the branch, tag or commit selected during installation.

## Releases

Release-please opens version and changelog pull requests from Conventional Commits. Merge the release PR to publish its tag and GitHub release. Plugin manifests are updated with their package versions. Family repositories maintain an independent version for each plugin.
