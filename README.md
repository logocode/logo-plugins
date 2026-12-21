# LOGO.com plugins

Connect Claude, Codex, ChatGPT or Cursor to [LOGO.com](https://logo.com) to import a logo you made in ChatGPT or another AI app, design a new one, build a website and connect a domain. The plugin also reads saved brand assets, site status, domain settings and account details. It runs through the LOGO.com Model Context Protocol (MCP) server at `https://mcp.logo.com/mcp`.

**Status:** in progress. LOGO.com is listed in [Claude's directory](https://claude.ai/directory/logo-com) and in [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac6e564a0e88191a1b3b53c49ad5fb7). You can also install the plugin from this repo's marketplaces in Claude Code and Codex, and from a local copy in Cursor. Claude setup has been tested; see the sign-in issue below. It isn't in the Cursor Marketplace yet, so Grok Bot can't install it yet. Setup for every app is also on [logo.com/mcp](https://logo.com/mcp).

## Bring your logo

Made a logo in ChatGPT or another AI app? Bring it to LOGO.com to build your brand, create a website and make matching business cards.

Attach a PNG, JPEG, WebP or SVG under 10 MB or provide a direct HTTPS image link. Ask “Import this logo for Cedar Bikes.” A successful import saves the artwork and creates a public brand profile. Only include contact details and social links you want to share publicly.

## What you'll need

- A LOGO.com account. Account summaries work on free plans.
- Tool access depends on the selected organization's plan and your permissions. Logo generation uses existing AI credits. Publishing a website or connecting a domain requires an eligible paid plan.
- Your LOGO.com sign-in. Your client asks you to sign in the first time it connects.

## Install

### Claude Code

```sh
claude plugin marketplace add logocode/logo-plugins
claude plugin install logo-com@logo-plugins
```

In a new session (or after `/reload-plugins`), run `/mcp`, choose `plugin:logo-com:logo-com` and sign in to LOGO.com.

### Claude (web and desktop)

Claude setup has been tested. Google and email-code sign-in can currently send users to the dashboard instead of OAuth consent. The redirect fix is pending deployment. Separate web and desktop validation has not been recorded.

1. Go to **Customize > Plugins > Add > Add marketplace** and enter `https://github.com/logocode/logo-plugins`.
2. Install **LOGO.com** from that marketplace.
3. Open the plugin's **Connectors** tab, connect LOGO.com and sign in.

You can also add LOGO.com from its [listing in Claude's directory](https://claude.ai/directory/logo-com).

### Codex

```sh
codex plugin marketplace add logocode/logo-plugins
codex plugin add logo-com@logo-plugins
codex mcp login logo-com
```

Then start a new thread. You can also install it from `/plugins` in the Codex CLI.

The sign-in step, `codex mcp login logo-com`, isn't verified yet. Codex finds the plugin's server under that name, but no one has signed in through it yet.

### ChatGPT

Open [LOGO.com in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac6e564a0e88191a1b3b53c49ad5fb7), add it, and sign in to LOGO.com when asked.

### Cursor and Grok Bot

Not in the Cursor Marketplace yet. Once it's listed, install **LOGO.com** from **Customize** in Cursor, or from **Plugins** in Grok Bot, and sign in to LOGO.com when asked. Grok Bot uses the Cursor Marketplace and your team's Cursor plugin settings, so a team admin may need to allow it. Grok Bot has no documented way to add a server by URL. [Cursor plugins](https://cursor.com/docs/plugins), [Grok Bot plugins](https://cursor.com/help/grok-bot/connect-plugins)

Until then, you can load it in Cursor from a copy of this repo:

```sh
git clone https://github.com/logocode/logo-plugins.git
mkdir -p ~/.cursor/plugins/local
cp -R logo-plugins/plugins/logo-com ~/.cursor/plugins/local/
```

Cursor picks up the folder within a few seconds. If it doesn't, run **Developer: Reload Window**. Then open **Customize** and sign in to the `logo-com` MCP server. Copy the folder rather than linking it, because Cursor skips symlinks that point outside `~/.cursor/plugins/local`. On Teams and Enterprise plans, an admin controls whether local plugins load, and on Enterprise they're off by default.

Sign-in from Cursor and Grok Bot hasn't been tested yet.

## What the plugins can do

See the [tool list and examples](plugins/logo-com/README.md#tools) for logo design, websites, domains and account access.

## Help and links

- Help: [help.logo.com](https://help.logo.com)
- Website: [logo.com](https://logo.com)
