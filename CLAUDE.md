# AGENTS Guideline

This repository is pre-alpha and under active development. The API is not stable and may change without a major version bump, so backwards compatibility is not guaranteed at this stage.
So developers of this repository DO NOT need to worry about breaking changes or maintaining backwards compatibility. We prefer to iterate quickly and make breaking changes as needed, rather than trying to maintain backwards compatibility.

## Policy

Follow the YANGI, SOLID, DRY, and KISS principles in all code and documentation. Prioritize simplicity, readability, and maintainability over cleverness or optimization. Avoid premature optimization and over-engineering. Strive for clear and concise code that is easy to understand and modify.

## Development Process

Run `mise install` first to install the toolchain and project tools.

At the end of a session, run `mise run ci` and make sure it passes. Use the narrower tasks while iterating:

```bash
mise run fmt      # Format
mise run lint     # Lint and policy checks
mise run test     # Tests
mise run ci       # Full required verification
```

## Commands

Run `mise install` first to install all tools.

```bash
mise run ci    # Run all ci:* tasks
mise run fmt   # Run all fmt:* tasks
mise run lint  # Run all lint:* tasks
mise run test  # Run all test:* tasks
```

## Tools

All tools are managed by mise. Run `mise install` to install them.

| Tool          | Purpose                             |
| ------------- | ----------------------------------- |
| uv            | Python package manager              |
| dprint        | Code formatter                      |
| prek          | Pre-commit hook runner              |
| shfmt         | Shell script formatter              |
| actionlint    | GitHub Actions linter               |
| zizmor        | GitHub Actions security linter      |
| shellcheck    | Shell script linter                 |
| ghalint       | GitHub Actions linter               |
| pinact        | Pin GitHub Actions versions to SHAs |
| go            | Go toolchain                        |
| golangci-lint | Go linter suite and formatter       |
| govulncheck   | Go vulnerability scanner            |

## Purpose

Reference implementation of MCP (Model Context Protocol) authorization with OAuth 2.1 in Go, following the MCP authorization spec (2025-06-18). Keycloak is the authorization server; a Go MCP server is the resource server; a Go CLI is the MCP client. The repo is built as a teaching artifact: git history is organized into phases so that `git diff phase-N phase-N+1` shows exactly what each part of the OAuth flow adds.

## Architecture

### Roles

- `keycloak/` — docker compose service plus a realm export (realm, client, test user, scopes). Provides RFC 8414 metadata, RFC 7591 dynamic client registration, RFC 8707 resource indicators, and JWKS.
- `cmd/server/` — MCP server over Streamable HTTP. Acts as OAuth 2.1 resource server: serves `/.well-known/oauth-protected-resource` (RFC 9728), returns 401 with `WWW-Authenticate: Bearer resource_metadata=...`, and verifies bearer JWTs (signature via JWKS, `iss`, `exp`, `aud`).
- `cmd/client/` — MCP client CLI. Parses the 401, discovers protected resource and authorization server metadata, registers itself via DCR, runs Authorization Code + PKCE with a localhost callback, and calls tools with the access token.
- `internal/` — shared code: MCP tool definitions, JWT/JWKS verification, PKCE helpers.
- `docs/` — one file per phase (`docs/phaseN.md`) with a sequence diagram, the RFCs introduced, a compare link to the previous phase, and run instructions. `docs/00-overview.md` maps roles to RFCs and explains how to read the history.

### Phase history

Each phase completes as a single commit on `main`, tagged `phase-N`, with a `phase/N` branch pointing at the same commit for the GitHub compare UI.

0. Plain MCP over Streamable HTTP, no auth
1. Static bearer token: server verifies a manually obtained Keycloak JWT
2. Discovery: 401 + protected resource metadata + authorization server metadata
3. Authorization Code + PKCE with a pre-registered client_id
4. Dynamic Client Registration replaces the fixed client_id
5. Per-tool scopes, 403 handling, refresh token rotation; client switches to the SDK's `auth.AuthorizationCodeHandler`

### Conventions

- Uses `github.com/modelcontextprotocol/go-sdk` (`mcp`, `auth`, `oauthex` packages). Phases 0-4 implement the client-side OAuth flow by hand so the mechanics are visible; phase 5 shows the SDK equivalent.
- Fixes go on top of `main`; phase tags are never moved. Docs state that tags are historical checkpoints and `main` is current.
- Never log or print full access tokens. Clients print decoded claims only.
- The MCP server must reject tokens whose `aud` does not contain its canonical resource URI. Token passthrough to upstream services is forbidden.
- mise tasks `phaseN` start the server and client for that phase against the compose Keycloak.
