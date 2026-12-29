# MCP integrations stack

This Compose project owns the Google Workspace and Slack MCP servers. Both
ports bind to `127.0.0.1`, so they are available to local tools only:

- Google Workspace MCP: `http://localhost:8005/mcp`
- Slack MCP: `http://localhost:8011`

## One-time migration

1. Copy the Google Workspace settings from the VMB `.env` to
   `integrations/.env` (start with `.env.example`).
2. Stop and remove the existing standalone containers, without removing
   volumes:

   ```sh
   podman stop gwork-mcp slack-mcp
   podman rm gwork-mcp slack-mcp
   ```

3. Start the integrations project:

   ```sh
   podman compose -f integrations/compose.yaml up -d
   ```

4. Once it is running, remove the Google Workspace settings from the VMB
   `.env`.

The existing `credentials_data` volume is declared as external and reused, so
the Google OAuth authorization is preserved. Do not run `podman volume rm
credentials_data`.

The morning importer starts both Compose projects when its named containers do
not yet exist. Its Google MCP URL remains `http://localhost:8005/mcp`.
