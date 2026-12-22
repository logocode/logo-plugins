# LOGO.com Cursor Marketplace materials

Status: **NOT SUBMITTED.** Draft materials prepared on 2026-10-09. Submitting is gated on ENG-9753 and Harrison's OK. Don't submit at cursor.com/marketplace/publish before both.

Cursor lists plugins from public Git repositories, and its team reviews each plugin and each update by hand. You submit the repository link at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish). [Plugins](https://cursor.com/docs/plugins), [Reference](https://cursor.com/docs/reference/plugins)

Grok Bot installs plugins from the Cursor Marketplace and follows the team's Cursor connector policy, so this one listing covers Grok Bot too. Grok Bot has no documented way for a user to add a server by URL. [Grok Bot for teams](https://cursor.com/docs/grok-bot/teams), [Connect plugins](https://cursor.com/help/grok-bot/connect-plugins)

## Submission

| Field | Value |
| - | - |
| Submit at | https://cursor.com/marketplace/publish |
| Repository | https://github.com/logocode/logo-plugins (public) |
| Marketplace manifest | `.cursor-plugin/marketplace.json`, marketplace `logo-plugins` |
| Plugin folder | `plugins/logo-com` |
| Plugin name | `logo-com`, permanent once published |
| Branch | `main` |

The form asks for organization name, organization handle (kebab-case), contact email, logotype URL (square SVG or PNG with a background), description, GitHub repository and website URL. You must be signed in.

## Listing

Cursor merges `plugins/logo-com/.cursor-plugin/plugin.json` over the marketplace entry, with the manifest's values taking precedence. The checklist also asks for a README that documents usage, which is `plugins/logo-com/README.md`.

| Field | Value |
| - | - |
| `name` | `logo-com` |
| `displayName` | LOGO.com. The reference doesn't list this field, but Cursor's plugin template sets it and Cursor 3.24.9 reads it. |
| `description` | LOGO.com is a logo maker and website builder. Create a logo design from a short brief, or bring a logo from ChatGPT or another AI app. Build, preview and publish a website, and check whether a domain name is available. |
| `version` | 0.1.11 |
| `author` | LOGO.com |
| `homepage` | https://logo.com |
| `repository` | https://github.com/logocode/logo-plugins |
| `license` | MIT |
| `keywords` | logo, branding, brand, design, logo maker, visual identity, website logo, logo import, upload logo, brand kit, logo design, website builder, website, landing page, domain name, domain availability |
| `logo` | `assets/cursor-logo.png` |

Cursor turns the relative `logo` path into a raw.githubusercontent.com URL at the listed commit.

What the plugin installs:

- The `logo-com` MCP server at `https://mcp.logo.com/mcp`, from `mcp.json`. The [tool list](../plugins/logo-com/README.md#tools) includes `import_logo` for automatic saving and `get_logo_import` for progress.
- The `create-logo`, `import-logo` and `build-website` skills, from `skills/`.

### Example prompts

1. Import the logo at this direct HTTPS image link for Cedar Bikes. Save #215946 as our main color.
2. What colors and fonts are saved for Cedar Bikes?
3. Use my saved Cedar Bikes logo to draft a website for our repair shop. Keep it private.
4. Create a logo for my coffee shop, Bean There.

For the first example, supply a working direct link to a sample image. Before import, tell the user the logo saves automatically and the public brand profile may show contact details and social links. Check progress with the same import ID. The import needs write access and room for a saved logo. Conversion can use AI allowance. Generation and site building use that allowance. These examples have not been run in Cursor or Grok Bot.

## Sign-in

The server signs users in with OAuth, through a client ID metadata document or dynamic client registration. Unauthenticated requests get `401` with a `WWW-Authenticate` header that names the resource metadata. Since 2026-12-04 it names no scope, because a connection covers every tool. The authorization server at `https://logo.com` advertises a registration endpoint and S256 PKCE. Add no headers, `auth` block or client ID to `mcp.json`. [MCP in Cursor](https://cursor.com/docs/mcp)

### Redirect URIs

The docs list two fixed redirect URIs:

- `https://www.cursor.com/agents/mcp/oauth/callback` for the web and Cursor Agents
- `http://localhost:8787/callback` for the desktop app

ENG-9625 also lists `cursor://anysphere.cursor-mcp/oauth/callback`. The docs don't mention it.

On 2026-10-09, Cursor 3.24.9 on macOS loaded the plugin against a local stand-in for the server. It sent this registration request on its own (`logo_uri` left out here):

```json
{
  "redirect_uris": ["https://www.cursor.com/agents/mcp/oauth/callback", "http://localhost:8787/callback"],
  "token_endpoint_auth_method": "none",
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "client_name": "Cursor",
  "scope": "logos account:read"
}
```

That request was recorded before 2026-12-04, when the server had those two scopes. The server now drops scope names it doesn't have at registration and sign-in, so a client that still sends them connects.

It didn't include the `cursor://` URI. The same app also contains these redirect URIs, which the docs don't mention:

- `cursor://anysphere.cursor-mcp/oauth/callback` and `cursor://anysphere.cursor-mcp/oauth/return`
- `https://www.cursor.com/bot/mcp/oauth/callback` and `grokbot://mcp/oauth/callback`, probably for Grok Bot
- `http://localhost:18787/callback`, `http://localhost:28787/callback` and `http://localhost:31787/callback`

Grok Bot's sign-in hasn't been observed, so its redirect URIs are unconfirmed. Check what each client actually registers before setting the allowlist.

Cursor also publishes a client ID metadata document at `https://cursor.com/oauth/mcp-client.json`. `https://logo.com` advertises support for these documents, but accepts only the ones on its allowlist. Before submitting, check that Cursor's is on it.

In that test, Cursor registered a client as soon as it loaded the plugin, before anyone clicked to sign in. When Cursor registers this way, installing the plugin creates a client registration at `https://logo.com` even if the user never signs in.

### Dependencies

- ENG-9751: sign in and run `list_logos` from Cursor desktop, Cursor web and Grok Bot, and record the results here. It creates a production client, so it needs Harrison's OK.

## Submission checklist

Checked on 2026-12-22 against the [submission checklist](https://cursor.com/docs/reference/plugins) and with Cursor's template validator, `scripts/validate-template.mjs` from [cursor/plugin-template](https://github.com/cursor/plugin-template) at commit `46216072`.

| Item | Status |
| - | - |
| Valid `.cursor-plugin/plugin.json` manifest | Pass |
| `name` is unique, lowercase and kebab-case | Pass. `logo-com` is the only plugin in this marketplace. Clashes with other public plugins weren't checked. |
| `description` explains the plugin's purpose | Pass |
| Every component has valid files and frontmatter | Pass. `create-logo`, `import-logo` and `build-website` each have `name` and `description`, and `mcp.json` parses. |
| Logo committed and referenced by relative path | Draft uses `assets/cursor-logo.png` |
| `README.md` documents usage and configuration | Pass. `plugins/logo-com/README.md` |
| Agent Plugins conform to the Agent Plugins schemas | Not applicable. This is a Cursor Plugin, not an Agent Plugin with a root `plugin.json`. |
| Every `${VAR}` in `mcp.json` is declared in the manifest | Not applicable. `mcp.json` has no variables. |
| Manifest paths are relative, with no `..` or absolute paths | Pass |
| Tested locally | Partly. On 2026-10-09, before this version's skills, `placement` and `mcpServers` path, Cursor 3.24.9 loaded the plugin from `~/.cursor/plugins/local/logo-com`. It found the `logo-com` server and showed it as needing authentication. That test pointed `mcp.json` at a local stand-in, because loading the real URL registers a production client (ENG-9751). The skill and logo in **Customize** weren't checked by eye, because screenshots were blocked. |
| Repo has `.cursor-plugin/marketplace.json` at its root with unique plugin names | Pass |

No official JSON schema exists for `.cursor-plugin/plugin.json` or `marketplace.json`. The [Agent Plugins schemas](https://agent-plugins.org/schemas) cover the root `plugin.json` format, which this package doesn't use.

## Remaining before submission

- With Harrison's OK, run ENG-9751. Sign in from Cursor desktop, Cursor web and Grok Bot with a premium account, run `list_logos`, and record the results here.
- Check in Cursor's **Customize** that the plugin shows as LOGO.com with its logo and the `create-logo`, `import-logo` and `build-website` skills.
- Confirm the existing `assets/cursor-logo.png` renders in the listing.
- Get Harrison's OK, then submit under ENG-9753.

## Review outcome

Not submitted. Record the outcome and the reviewer's feedback here.
