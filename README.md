# Nexsus for Hermes

Connect [Hermes Agent](https://hermes-agent.nousresearch.com/) to a Nexsus workspace using the production Nexsus MCP endpoint and native OAuth 2.1.

## What this package configures

- **Endpoint:** `https://app.nexsus.com.au/mcp`
- **Authentication:** Hermes-owned OAuth 2.1 with protected-resource discovery, PKCE, dynamic client registration where supported, and profile-scoped token storage.
- **Initial tool surface:** only `nexsus_query` and `nexsus_reference`.
- **Additional wrappers:** MCP resource and prompt wrappers are disabled.
- **Write safety:** the server is marked `untrusted`. If a user later enables a write-capable Nexsus tool, Hermes requires approval for each call unless approval prompts have been disabled. Unattended runs fail closed for such calls.

The package contains only declarative Hermes plugin metadata. It does not include,
vendor, mirror, or publish any Nexsus V7 application, engine, or workspace
source code. It contains no credentials, client secret, API key, telemetry,
executable code, or background process. It makes no network call itself; Hermes
connects to the configured MCP endpoint only after the package is enabled.

## Install

This package requires Hermes support for OAuth and native tool policy in portable MCP packages. Until that upstream Hermes change is released, use a Hermes build containing the change rather than a stable release.

```bash
hermes plugins install dbnexsus/nexsus-hermes-plugin
hermes plugins enable nexsus
```

When Hermes asks for authorization, complete the Nexsus OAuth flow for the account and workspace you intend to use. Start a new session or reload MCP tools after authorization.

## Tool access

The default read-only tools are:

- `nexsus_query` — query workspace records and read model metadata.
- `nexsus_reference` — read Nexsus grammar and product reference material.

To review or enable record writes, schema changes, or governance operations, explicitly update the server's native MCP tool configuration. Available data and operations are determined by the permissions granted to the authorized Nexsus account.

## Privacy and support

Nexsus policies and support:

- [Privacy](https://www.nexsus.com.au/privacy.html)
- [Security](https://www.nexsus.com.au/security.html)
- [Terms](https://www.nexsus.com.au/terms.html)
- [Support](https://www.nexsus.com.au/support.html)

Do not send passwords, API keys, OAuth tokens, or one-time codes to support. Report security concerns through the contact in Nexsus's published [security.txt](https://www.nexsus.com.au/.well-known/security.txt).

## Development validation

From a Hermes checkout that includes portable MCP OAuth and tool-policy support:

```bash
hermes plugins validate /path/to/nexsus-hermes-plugin --install-deps
```

Before a catalog submission, validate a clean-profile production OAuth flow, saved-token reconnection, the read-only tool allowlist, and approval gating for every write-capable tool.
