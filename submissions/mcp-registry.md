# LOGO.com MCP Registry listing

Status: **PUBLISHED** on 2026-12-22 as version 1.0.0.

The [MCP Registry](https://registry.modelcontextprotocol.io) is the public list of MCP servers that other directories copy from. The listing is [`server.json`](../server.json) at the root of this repo. It covers the remote server at `https://mcp.logo.com/mcp`, not the plugin package. `repository` points here because the server's own code is private. The registry is [in preview](https://modelcontextprotocol.io/registry/about), so its format can still change.

## Name

`com.logo/mcp`. It names no feature, so it stays true as the server gains tools. Registry search matches the name only, not the title or description, so searches for `logo` find it and searches for `website` don't. Changing the name later means publishing a second listing and retiring the first.

The `com.logo/` part requires proof that we own `logo.com`.

## Publish

1. Install the [`mcp-publisher` tool](https://modelcontextprotocol.io/registry/quickstart).
2. Prove ownership of `logo.com` with [DNS authentication](https://modelcontextprotocol.io/registry/authentication#dns-authentication). Generate the key pair outside this repo. Add the TXT record to `logo.com` itself, not to a subdomain.
3. From the root of this repo, run `mcp-publisher validate`, then sign in with `mcp-publisher login dns --domain logo.com --private-key-file <path>`. The file holds the key in hex, not the PEM file that OpenSSL writes. The PEM key is in the company password manager. Delete any local copy afterwards.
4. Run `mcp-publisher publish`.
5. Check the result at `https://registry.modelcontextprotocol.io/v0.1/servers?search=com.logo`.

## Update

A published version can't be edited. Raise `version` in `server.json` and publish again when the title, description, icons or server address changes. The version belongs to this listing and doesn't follow the plugin's version. New tools don't need an update, because apps read the tool list from the server.
