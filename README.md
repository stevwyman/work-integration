# MCP integrations stack

This Compose project owns the Google Workspace and Slack MCP servers. Both
ports bind to `127.0.0.1`, so they are available to local tools only:

- Google Workspace MCP: `http://localhost:8005/mcp`
- Slack MCP: `http://localhost:8011`

Google OAuth uses the loopback callback `http://localhost:8005/oauth/callback`,
on the same local-only port as the Google MCP endpoint.

## One-time migration

1. Copy `.env.example` to `.env` and set the Google OAuth client ID and
   secret. Runtime settings are defined in `compose.yaml`.
2. Stop and remove the existing standalone containers, without removing
   volumes:

   ```sh
   podman stop gwork-mcp slack-mcp
   podman rm gwork-mcp slack-mcp
   ```

3. Start the integrations project:

   ```sh
   podman compose -f compose.yaml up -d
   ```

4. Configure VMB operations with this repository's Compose path so the
   morning importer can start the integrations stack when needed.

The existing `credentials_data` volume is declared as external and reused, so
the Google OAuth authorization is preserved. Do not run `podman volume rm
credentials_data`.

Slack authentication and cache data are stored in the external
`slack_mcp_data` volume. Do not remove that volume unless the Slack MCP should
be signed out and its cache discarded.

The morning importer starts both Compose projects when its named containers do
not yet exist. Its Google MCP URL remains `http://localhost:8005/mcp`.
