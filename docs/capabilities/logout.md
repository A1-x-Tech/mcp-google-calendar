# Google Calendar: Disconnect from Google — MCP tool

**Google Calendar MCP tool:** Deletes the locally stored login; the app's access at Google stays in place, and environment credentials are left untouched.

Technical name: `logout`

## What task it solves

> I want to disconnect this server from my Google account.

Deletes `~/.config/mcp-google-calendar/credentials.json`, so the server stops acting as that account. Nothing is revoked at Google: Google revokes access for the whole OAuth app at once, which would also disconnect every other server signed in with the same Google account through it. After this, data tools fail with the "not connected" message until a new login or env credentials are provided.

## When to use it

Before handing the machine to someone else, to switch accounts cleanly (although `start_login` under the new account also replaces the old login), or when the user asks to disconnect. If a token may have leaked, `logout` is not enough: remove the app's access at https://myaccount.google.com/permissions, then log in again.

## What to provide

Nothing — the tool takes no parameters.

## What it returns

Compact JSON: `removed`, `envTokenStillSet` and a `note` on removing the app's access at Google.

## What changes

Deletes the stored login permanently — there is no undo; reconnecting needs a fresh browser consent. Tokens supplied via `GOOGLE_CALENDAR_*` environment variables are NOT touched (`envTokenStillSet: true` warns when they still keep the server connected). Calendar data is not modified. Nothing is revoked at Google; to remove the app's access too, use https://myaccount.google.com/permissions, which signs out every server that uses the same OAuth app with this account.

## Example request

> Disconnect my Google Calendar account from this assistant.

## Errors and limitations

Only the stored in-chat login is removed — environment credentials must be removed from the MCP client config manually, followed by a restart. The app's access at Google is not revoked by this tool.

## Related MCP tools

- [Check the Google connection](./auth-status.md) — `auth_status`
- [Start the Google login](./start-login.md) — `start_login`

## Technical details

- **Impact:** destructive operation
- **Group:** Connection & login
- **Description source:** `registerGoogleAuth` (@a1-x-tech/mcp-google-auth), wired in `src/tools/auth.ts`
- [Full technical reference](../TOOLS.md)
- [All MCP capabilities](./index.md)
