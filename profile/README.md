# Restore Hub

Discord verification, member restore and server backups. [restorehub.net](https://restorehub.net)

Members verify once through Restore Hub. If your server is raided, nuked or banned, you restore its
channels and roles from a backup and pull verified members into the new server. Everything the
dashboard does is also in the [REST API](https://api.restorehub.net/api/v1/openapi.json)
(`Authorization: Bearer rh_...`), the MCP server and the "Login with Discord" widget.

## Start here

| I want to... | Go to |
|---|---|
| Call the API from TypeScript | [restorehub-sdk](https://github.com/restorehub-dev/restorehub-sdk) (`@restorehub/sdk`) |
| Call it from Python | [restorehub-python](https://github.com/restorehub-dev/restorehub-python) (`pip install restorehub`) |
| Add "Login with Discord" to my site | [restorehub-widget](https://github.com/restorehub-dev/restorehub-widget), then [restorehub-nextjs-quickstart](https://github.com/restorehub-dev/restorehub-nextjs-quickstart) |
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
| [restorehub-widget](https://github.com/restorehub-dev/restorehub-widget) | Embeddable "Login with Discord" widget, `@restorehub/widget` |
| [restorehub-github-action](https://github.com/restorehub-dev/restorehub-github-action) | Call the API, run backups or verify webhooks from GitHub Actions |
| [restorehub-nextjs-quickstart](https://github.com/restorehub-dev/restorehub-nextjs-quickstart) | Widget login + server-side token check + session in Next.js |
| [restorehub-express-webhooks-quickstart](https://github.com/restorehub-dev/restorehub-express-webhooks-quickstart) | Signed webhook receiver in Express |
| [restorehub-fastapi-quickstart](https://github.com/restorehub-dev/restorehub-fastapi-quickstart) | Widget token check + webhooks in FastAPI |
| [restorehub-discord-gated-discounts](https://github.com/restorehub-dev/restorehub-discord-gated-discounts) | Discount codes unlocked by Discord guild membership or roles |
| [restorehub-ai-agent-quickstart](https://github.com/restorehub-dev/restorehub-ai-agent-quickstart) | An agent on the MCP server with a safely scoped key |
| [restorehub-skills](https://github.com/restorehub-dev/restorehub-skills) | Claude Code skills for the API, widget, webhooks, backups, pulls, CLI, MCP |
| [restorehub-recipes](https://github.com/restorehub-dev/restorehub-recipes) | Ready-made verify page, widget and security presets |

## Links

[Docs](https://restorehub.net/docs) · [API reference](https://api.restorehub.net/api/v1/openapi.json) ·
[AGENTS.md](https://restorehub.net/agents.md) · [Status and support](mailto:support@restorehub.net)
