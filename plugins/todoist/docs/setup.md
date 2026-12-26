# Todoist connection setup

A personal API token works without an OAuth app. For OAuth, register the Switchboard callback URL with the Todoist app and save its client ID and client secret in plugin settings. Under Advanced, use data:read for read-only access. The default scopes also allow editing and deleting tasks.

Switchboard sends API requests only to api.todoist.com under /api/v1. Include that prefix in relative paths. OAuth uses todoist.com without PKCE. The API reference comes from developer.todoist.com. Disconnecting removes local access. Revoke the app separately in Todoist.

After upgrading from an earlier version, re-enter OAuth settings and create new connections. Update saved calls to use the new connections.
