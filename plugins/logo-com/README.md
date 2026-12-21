# LOGO.com

Design logos, build websites, check domains and manage brand assets through your [LOGO.com](https://logo.com) account. The plugin uses the LOGO.com Model Context Protocol (MCP) server at `https://mcp.logo.com/mcp`.

## Requirements

- A LOGO.com account. Account summaries work on free plans.
- Tool access depends on the selected organization's plan and your permissions. Logo generation uses existing AI credits. Publishing a website or connecting a domain requires an eligible paid plan.
- Your LOGO.com sign-in. Your client opens a LOGO.com sign-in page the first time it connects.

## Tools

| Tool | What it does |
| --- | --- |
| `get_account` | Reads account inventory, plan and remaining AI usage for the selected organization. |
| `list_logos` | Lists saved logos, newest first, 50 at a time, with previews and editor links. Can page further or find logos by business name. |
| `get_logo` | Reads a saved logo’s colors, fonts, previews and plan-eligible downloads. |
| `generate_logos` | Creates up to four draft logo concepts using existing AI credits. |
| `get_logo_generation` | Checks a logo generation job and returns any designs ready to review. |
| `get_site` | Lists websites or reads one site’s publication and domain status. |
| `build_site` | Starts a private website draft from a business name and brief. |
| `edit_site` | Revises an existing draft or answers a question from the site builder. |
| `get_site_run` | Checks a website build, edit or publish run. |
| `stop_site_run` | Stops queued or running website work. Changes already made stay in the draft. |
| `view_site` | Reads a draft’s pages and captures desktop or phone screenshots. |
| `publish_site` | Publishes the current draft to its public address on explicit request. |
| `connect_site_domain` | Connects an owned domain or checks its connection. For a LOGO.com-managed domain, it sets the records the website needs, replacing what that address pointed to, and a `www` address also forwards the root domain to it. For external domains, the tool returns the records to add at your provider. |
| `get_domain` | Reads registration, settings and domain name system (DNS) records for an owned LOGO.com domain. |
| `check_domain_health` | Checks live DNS for an owned domain and explains any website or business email issues. |

Save new logo designs in the LOGO.com editor. Website edits stay private in the draft until publication. Full brand-kit exports are available on [logo.com](https://logo.com).

## Try it

- “Create four logo concepts for Cedar & Spoke, a neighborhood bicycle repair shop.”
- “Build a website draft for Cedar & Spoke and show me a desktop preview.”
- “Check whether the website and business email are set up on my domain.”

## Cursor and Grok Bot

The plugin isn't in the Cursor Marketplace yet. Once it's listed, install LOGO.com from **Customize** in Cursor, or from **Plugins** in Grok Bot. Until then, copy this folder to `~/.cursor/plugins/local/logo-com` and Cursor loads it; see the [repo README](https://github.com/logocode/logo-plugins#cursor-and-grok-bot). Sign in to the `logo-com` MCP server the first time you use it.

## Troubleshooting

- **A tool refuses your request.** Check the organization selected at sign-in, your permissions and its plan. Logo generation also needs available AI credits.
- **Sign-in fails, or the tools stop working.** Sign in again:
  - Claude Code: run `/mcp`, choose `plugin:logo-com:logo-com` and authenticate.
  - Claude on the web or desktop: open the plugin's **Connectors** tab and connect LOGO.com again.
  - Codex: run `codex mcp logout logo-com`, then `codex mcp login logo-com`.
  - Cursor or Grok Bot: open the plugin in **Customize** in Cursor, or **Plugins** in Grok Bot, and sign in again.
- **Designs are still being created.** Ask Claude or Codex to check on them in a moment. It should keep checking the same job rather than start a new generation.
- **A new design is missing from your account.** New designs are drafts until you open one in the LOGO.com editor and save it.

## Help and links

- Help: [help.logo.com](https://help.logo.com)
- Website: [logo.com](https://logo.com)
- Privacy policy: [logo.com/privacy-policy](https://logo.com/privacy-policy)
- Terms: [logo.com/terms-and-conditions](https://logo.com/terms-and-conditions)
