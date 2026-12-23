# LOGO.com Claude directory materials

Status: the MCP connector is listed at https://claude.ai/directory/logo-com. The copy below went live on 2026-12-22. The plugin bundle, version 0.1.12, was approved and published the same day. The prior portal snapshot was recorded on 2026-12-16.

Claude's directory takes two submissions from the developer portal at [claude.ai/directory/manage](https://claude.ai/directory/manage). Submit the MCP connector for `https://mcp.logo.com/mcp` first, then the plugin bundle from this repo. The bundle's `.mcp.json` already points at the same URL, so people who install both see one set of tools. [Process](https://claude.com/docs/directory/publish)

The submitter needs a Pro, Max, Team or Enterprise plan. On Team and Enterprise, an Owner submits. On Enterprise, an Owner can also give other members the Directory permission through a custom role.

## 1. MCP connector

[Form reference](https://claude.com/docs/connectors/building/submission)

### Listing

| Field | Limit | Value |
| --- | --- | --- |
| Server name | 100 characters | LOGO.com |
| One-liner | 200 characters | Logo maker and website builder. Create a logo design or bring one you made in ChatGPT, get its files, colors and fonts, publish a website and check if a domain name is available. |
| Categories | 1 to 5 | Creative, Sales and marketing |
| Documentation URL | | https://github.com/logocode/logo-plugins/tree/main/plugins/logo-com |
| Privacy policy URL | | https://logo.com/privacy-policy |
| Support contact | | https://help.logo.com/ |
| Icon | | https://cdn.logo.com/claude-directory/logo-com-app-mark-blue.svg |
| URL slug | Permanent once published | `logo-com`, to match the plugin name |

#### Description

LOGO.com is a logo maker and website builder for small businesses. Tell Claude your business name and the style you like, and get up to four editable logo designs to choose from.

Already have a logo, perhaps one you made in ChatGPT or another AI app? Give Claude your business name and a direct HTTPS link to the image. PNG, JPEG, WebP and SVG files under 10 MB work. LOGO.com turns the artwork into editable vector shapes and saves it with any colors, fonts and slogan you add.

Saving or importing a logo creates a public brand profile. Only include contact details and social links you want to share publicly, or ask Claude to keep the profile private.

Find your saved logos and get their colors, fonts and files. Build a website or landing page from a short brief or a saved logo, preview the private draft, ask for changes and publish it when you choose. Check whether a domain name is available, connect a domain you own, and check your website and business email setup. You can also see site traffic, form submissions, your plan and remaining AI usage.

Sign in to LOGO.com and choose an organization. Choose View and make changes to create, import or edit. Your role and plan decide what you can do, including which file types you can download and whether you can publish or connect a domain. Designing logos and building or editing websites use your AI allowance. Converting artwork can also use it. Saved logos count toward your plan's limit.

### Use cases

- **Primary use cases:** importing existing artwork for branding, browsing saved logos and their brand assets, building and previewing a website draft, and checking a domain's website and business email setup.
- **Before connecting:** a LOGO.com account on any plan, including Free. Imports require write access and a saved logo slot. Conversion can use AI allowance. Generating logos and building or editing websites use the AI allowance the account already has, and publishing or connecting a domain needs an eligible paid plan.
- **Reads or writes:** both.

| Tool | Reads or writes | Annotations |
| --- | --- | --- |
| `import_logo` | Fetches an image and saves a logo and a brand profile, public by default | `readOnlyHint: false`, `destructiveHint: false`, `openWorldHint: true` |
| `get_logo_import` | Checks the caller's import | `readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: false` |
| `get_account`, `list_logos`, `get_logo`, `get_logo_generation`, `get_site`, `get_domain`, `get_site_run`, `view_site`, `get_site_traffic`, `list_form_submissions`, `get_subscriptions`, `list_invoices`, `get_invoice_receipt` | Read | `readOnlyHint: true` |
| `check_domain_health`, `search_domains` | Public lookup | `readOnlyHint: true`, `openWorldHint: true` |
| `generate_logos`, `build_site` | Create a draft | `readOnlyHint: false`, `destructiveHint: false` |
| `save_logo_design` | Saves a selected logo and creates a brand profile, public by default | `readOnlyHint: false`, `destructiveHint: false`, `openWorldHint: true` |
| `apply_domain_fix` | Add approved missing DNS records | `readOnlyHint: false`, `destructiveHint: false`, `openWorldHint: true` |
| `edit_site`, `stop_site_run` | Change a draft or stop work | `destructiveHint: true` |
| `publish_site`, `unpublish_site` | Puts the draft live, or takes the site offline, on request | `destructiveHint: true`, `openWorldHint: true` |
| `connect_site_domain` | Sets a managed domain's records, replacing what the address pointed to | `destructiveHint: true`, `openWorldHint: true` |

Every tool has a `title`. Annotations come from the server, so fix flags there, not here. After a server change, press **Sync from server** and **Update the copy reviewers see** in the portal. [Review criteria](https://claude.com/docs/connectors/building/review-criteria)

### Example prompts

Proposed for the next carousel. Someone who has just connected often has no saved logo, website or domain, so the first two work without any. The first needs a run on the reviewer account and a new screenshot. Keep "Use LOGO.com" in it: on 2026-12-23 the same request without it made Claude draw the logos with Claude Design instead of calling LOGO.com.

1. Use LOGO.com to create three logo ideas for my coffee shop, Bean There.
2. Can you draft a website for Cedar & Spoke, a neighborhood bike repair shop, and show me a preview before it goes live?
3. Can you show me my saved logos and pull up the colors, fonts, and download files?

Add this import prompt once it has been tested with a working link:

> Import the logo at this direct HTTPS image link for Cedar Bikes and save #215946 as our brand color.

The previous carousel follows. Its test results predate logo import.

The directory policy asks for at least three working examples. [Policy 3E](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy) The portal pairs these with the carousel screenshots:

1. Can you show me my saved logos and pull up the colors, fonts, and download files?
2. Can you draft a website for Cedar & Spoke, a neighborhood bike repair shop, and show me a preview before it goes live?
3. Can you check the domain connected to my website and tell me whether my website and business email are set up correctly?

The three original prompts were run on the reviewer account on 2026-12-15. Both import tools still need a live check.

### Company and authentication

- **Company:** LOGO.com, https://logo.com. Enter the primary contact for review updates only in the portal.
- **Authentication:** OAuth with client ID metadata documents or dynamic client registration. The server answers unauthenticated requests with `401` and a `WWW-Authenticate` header naming its resource metadata. The user chooses View only or View and make changes at consent. The authorization server at `https://logo.com` supports S256 PKCE.
- **Redirect URIs the authorization server must accept** ([authentication](https://claude.com/docs/connectors/building/authentication)):
  - `https://claude.ai/api/mcp/auth_callback` for claude.ai, the desktop and mobile apps, and Cowork.
  - `http://localhost/callback` and `http://127.0.0.1/callback` on any port, for Claude Code.
- Claude gives the discovery, registration and token endpoints 10 seconds to respond.

### Data handling

- **Underlying API:** LOGO.com's own.
- **Personal health data:** no.
- **Sponsored content:** no.

### Test account

Don't enter credentials in the portal or commit them here. If the listing goes to Verified review, a reviewer asks for test access by email. [Submission](https://claude.com/docs/connectors/building/submission) Have this ready:

- credentials for a premium account populated with sample logos, with known colors, fonts and working downloads
- a free saved logo slot and enough AI usage for conversion and generation
- every step needed to connect

You must also confirm in the form that you ran every tool. [Review criteria](https://claude.com/docs/connectors/building/review-criteria)

### Compliance acknowledgements

All seven are required. Notes on the ones that need thought:

- **AI media generation.** The policy permits "Design-focused software that uses AI models to create visual aids (such as slides, diagrams, charts, UI mockups, logos, or other design assets)", "provided the developer does not offer standalone image generation as a primary service." LOGO.com is a logo and brand design product, not a general image generator, and the tools make logos and websites, not standalone images. The review criteria page lists only "diagrams, charts, or UI mockups" as allowed design output, so be ready to point the reviewer at the policy wording. [Policy 4B](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)
- **Financial transactions.** The tools don't move money or make purchases. Generating logos and building or editing websites use the AI allowance the account already has. Converting imported artwork can also use it.
- **Prompt injection.** Tool descriptions come from the server. Check that none tell Claude to call tools the user didn't ask for, or promote LOGO.com products.
- **Conversation data.** The server must not log or keep conversation content beyond what the tools need. [Policy 1D](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)
- **Public documentation.** This must be live by the publish date. The plugin README covers the tools, requirements, troubleshooting and support. [Policy 3C](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)

## 2. Plugin bundle

Submit after the connector. [Form reference](https://claude.com/docs/plugins/submit)

| Field | Value |
| --- | --- |
| Repository | `logocode/logo-plugins` |
| Plugin path | `plugins/logo-com` |
| Branch or tag | `main`, or a release tag made with `claude plugin tag plugins/logo-com` |
| Update checks | GitHub push webhook |

The form reads the listing from `plugins/logo-com/.claude-plugin/plugin.json` and `plugins/logo-com/README.md`. To change the listing, edit those files and validate again.

Data handling answers:

- **Reads or stores personal data:** LOGO.com stores the artwork and brand details supplied for import. A public profile can display supplied contact details and social links. The plugin has no separate store.
- **Sends data anywhere besides its declared connector:** no.
- **How long it keeps data:** the import result is available for 24 hours after completion. The saved logo and profile remain in the account. Confirm retention details with the service owner.
- **Intended for people under 18:** no.

The form asks for four acknowledgements and a contact email. Confirm both in the portal.

### Pre-submission checklist

Checked on 2026-10-07 against the [pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist) and with `claude plugin validate --strict plugins/logo-com`:

| Item | Status |
| --- | --- |
| Name `logo-com`: lowercase, digits and hyphens, at most 64 characters, not reserved | Pass |
| README in the plugin folder with at least 40 words outside code blocks | Pass |
| `license` set in `plugin.json` (MIT) | Pass |
| `description`, `author` and `version` set | Pass |
| Remote server has `type: http` and an absolute `https://` URL | Pass |
| Only regular files: no symlinks, submodules or LFS pointers in the plugin folder | Pass |
| File types: JSON, Markdown and one PNG, the icon | Pass |
| No secrets or credentials | Pass |

A plugin with only a connector is complete, but the docs say most product plugins also ship skills. [What to build](https://claude.com/docs/connectors/building/what-to-build)

## Remaining steps

- Remove the six `migration-test` DNS records from the reviewer account's domain, which predate it.
- After the server's annotation change deploys, press **Sync from server** and **Update the copy reviewers see**.

## Review outcome

Connector: listed. Plugin bundle: `bfb07f6` published on 2026-12-22. Versions `ccb5b48` and `2c49303` were refused that day with "Images or fonts that can't be checked". The first had extra images. In the second, the other stores' manifests still named the icon, so each store now has its own folder. Record reviewer feedback here.
