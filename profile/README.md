# Restore Hub

Discord verification, member restore and server backups. [restorehub.net](https://restorehub.net)

## Login with Restore Hub (OIDC)

Add "Login with Restore Hub" to any app with a standard OpenID Connect library (Auth.js, Authlib, openid-client, ...).
Signing in verifies the member on your Restore Hub server, and `sub` is their Discord user id.

- Issuer `https://api.restorehub.net/api/oauth2`, discovery `https://api.restorehub.net/.well-known/openid-configuration`
- Authorization code + PKCE (S256), refresh tokens, public or confidential clients
- Scopes `openid profile email guilds offline_access`

Quickstarts: [Next.js (Auth.js)](https://github.com/restorehub-dev/restorehub-nextjs-quickstart) ·
[FastAPI (Authlib)](https://github.com/restorehub-dev/restorehub-fastapi-quickstart) ·
SDK helpers in [`@restorehub/sdk`](https://github.com/restorehub-dev/restorehub-sdk) and
[`restorehub`](https://github.com/restorehub-dev/restorehub-python) (Python) ·
[Agent skill](https://github.com/restorehub-dev/restorehub-skills/tree/main/skills/login-with-restorehub)

Members verify once through Restore Hub. If your server is raided, nuked or banned, you restore its
channels and roles from a backup and pull verified members into the new server. Everything the
dashboard does is also in the [REST API](https://api.restorehub.net/api/v1/openapi.json)
(`Authorization: Bearer rh_...`), the MCP server, and Login with Restore Hub (OIDC).

## Start here

| I want to... | Go to |
|---|---|
| Call the API from TypeScript | [restorehub-sdk](https://github.com/restorehub-dev/restorehub-sdk) (`@restorehub/sdk`) |
| Call it from Python | [restorehub-python](https://github.com/restorehub-dev/restorehub-python) (`pip install restorehub`) |
| Add "Login with Restore Hub" to my site | [restorehub-nextjs-quickstart](https://github.com/restorehub-dev/restorehub-nextjs-quickstart), [restorehub-fastapi-quickstart](https://github.com/restorehub-dev/restorehub-fastapi-quickstart) |
| Receive webhooks | [restorehub-express-webhooks-quickstart](https://github.com/restorehub-dev/restorehub-express-webhooks-quickstart) |
| Let an AI agent manage my server | [restorehub-mcp](https://github.com/restorehub-dev/restorehub-mcp), [restorehub-ai-agent-quickstart](https://github.com/restorehub-dev/restorehub-ai-agent-quickstart), [restorehub-skills](https://github.com/restorehub-dev/restorehub-skills) |

## Repositories

| Repo | What it is |
|---|---|
| [restorehub-sdk](https://github.com/restorehub-dev/restorehub-sdk) | TypeScript SDK, `@restorehub/sdk` |
| [restorehub-python](https://github.com/restorehub-dev/restorehub-python) | Python SDK, `restorehub` on PyPI |
| [restorehub-go](https://github.com/restorehub-dev/restorehub-go) | Go SDK |
| [restorehub-rust](https://github.com/restorehub-dev/restorehub-rust) | Rust SDK |
| [restorehub-ruby](https://github.com/restorehub-dev/restorehub-ruby) | Ruby SDK |
| [restorehub-php](https://github.com/restorehub-dev/restorehub-php) | PHP SDK |
| [restorehub-dotnet](https://github.com/restorehub-dev/restorehub-dotnet) | .NET SDK |
| [restorehub-java](https://github.com/restorehub-dev/restorehub-java) | Java SDK |
| [restorehub-cli](https://github.com/restorehub-dev/restorehub-cli) | `restorehub` command line tool |
| [restorehub-mcp](https://github.com/restorehub-dev/restorehub-mcp) | MCP server for Claude, Cursor and other agents |
| [restorehub-openapi](https://github.com/restorehub-dev/restorehub-openapi) | OpenAPI 3.1 spec for `/api/v1` |
| [restorehub-github-action](https://github.com/restorehub-dev/restorehub-github-action) | Call the API, run backups or verify webhooks from GitHub Actions |
| [restorehub-nextjs-quickstart](https://github.com/restorehub-dev/restorehub-nextjs-quickstart) | Login with Restore Hub in Next.js (Auth.js) |
| [restorehub-express-webhooks-quickstart](https://github.com/restorehub-dev/restorehub-express-webhooks-quickstart) | Signed webhook receiver in Express |
| [restorehub-fastapi-quickstart](https://github.com/restorehub-dev/restorehub-fastapi-quickstart) | Login with Restore Hub (Authlib) + webhooks in FastAPI |
| [restorehub-discord-gated-discounts](https://github.com/restorehub-dev/restorehub-discord-gated-discounts) | Discount codes unlocked by Discord guild membership or roles |
| [restorehub-ai-agent-quickstart](https://github.com/restorehub-dev/restorehub-ai-agent-quickstart) | An agent on the MCP server with a safely scoped key |
| [restorehub-skills](https://github.com/restorehub-dev/restorehub-skills) | Claude Code skills for OIDC login, the API, webhooks, backups, pulls, CLI, MCP |
| [restorehub-recipes](https://github.com/restorehub-dev/restorehub-recipes) | Ready-made verify page and security presets |

The "Login with Discord" widget (`@restorehub/widget`) is deprecated. Use Login with Restore Hub (OIDC) instead.

## Links

[Docs](https://restorehub.net/docs) · [API reference](https://api.restorehub.net/api/v1/openapi.json) ·
[AGENTS.md](https://restorehub.net/agents.md) · [Status and support](mailto:support@restorehub.net)
