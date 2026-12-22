# LOGO.com

Made a logo in ChatGPT or another AI app? Bring it to LOGO.com to build your brand, create a website and make matching business cards. LOGO.com is also a logo maker and website builder, so you can design a new logo, build a website and check domain names from the same chat. The plugin connects to the [LOGO.com](https://logo.com) Model Context Protocol (MCP) server at `https://mcp.logo.com/mcp`.

## Import a logo

Attach a PNG, JPEG, WebP or SVG under 10 MB and give your business name. If your app can't pass the image, attach the exported file or share a direct HTTPS link to it. In Claude, use a direct link. The link must open the image itself without redirects.

**Importing automatically saves your logo and creates a public brand profile.** Only include contact details and social links you want to share publicly, or ask for the profile to be private. You can also add a slogan, industry, up to five hex colors, a background color, up to ten font families, a business description and brand values.

> Import the attached logo for Cedar Bikes. Our slogan is Ride on and our colors are #215946 and #F3B562.

LOGO.com keeps supported SVG paths and converts other supported artwork into vector shapes. You get a preview and editor link after saving. Brand fonts are available for other materials. Lettering in the artwork stays as shapes. All supplied colors are saved initially. A later design edit can replace colors absent from the artwork.

An import counts toward your saved logo limit and conversion can use AI allowance. A website starts only when you request one.

## Access

Sign in and choose an organization. **View only** refuses every change, including generating a design. **View and make changes** is selected by default. Your role and plan still apply. Generating logos and building or editing sites use the organization's existing AI allowance.

Billing is always read-only. You can see amounts for existing subscriptions and invoices. Tools don’t display purchase prices or checkout links. They can’t buy, renew or cancel anything.

## Tools

### Read only

- `get_account` Check your plan, remaining AI usage, domains, mailbox setup, websites and saved logo count. Email messages stay private.
- `list_logos` Find saved logos by the start of a business name or browse 50 per page. Includes previews and editor links.
- `get_logo` Get colors, fonts, previews, the public brand page link and downloads allowed by your plan. Options include PNG, SVG, PDF, animation where available, monochrome and transparent variants, favicons, social images and ZIP files.
- `get_logo_import` Check the same import for up to 25 seconds. Results are available for 24 hours after completion.
- `get_logo_generation` Check an existing generation and see the designs that are ready.
- `get_site` Search by site name or subdomain, browse 10 per page or inspect one site and its publication and domain status.
- `get_site_run` Check progress on a build, edit or publication.
- `view_site` Preview a website draft on desktop or mobile.
- `list_form_submissions` Count submissions by form or site. Paid plans and active trials can also read the 10 most recent answers.
- `get_site_traffic` See visitors, page views, clicks and sources for a published site over the last 30 days by default, up to 91 days. Requires a paid plan or active trial.
- `search_domains` Check availability across up to 11 domain endings. Each result links to its LOGO.com search page. Nothing is reserved or purchased.
- `get_domain` Read registration, forwarding, nameservers and Domain Name System (DNS) settings for a domain you own.
- `check_domain_health` Check live DNS for website and email problems. Preview eligible fixes without changing anything.
- `get_subscriptions` Review current subscriptions, their renewal or end dates and known renewal amounts.
- `list_invoices` See up to 10 recent paid or open invoices and the amounts already billed or still due.
- `get_invoice_receipt` Request a Stripe receipt for a paid invoice. Anyone with the link can open it until it expires. Keep it private.

### Make changes

- `import_logo` Save existing artwork with brand details and create a brand profile, public unless you ask for it to be private. A slow import returns an ID to check.
- `generate_logos` Generate up to four editable designs or make variations of an earlier design. Drafts stay unsaved until you choose one.
- `save_logo_design` Save a selected design within 24 hours of generation and create a brand profile, public unless you ask for it to be private. Repeating the same save returns the existing logo.
- `build_site` Start a private website draft from a business name and brief. Optionally use the branding of a saved logo.
- `edit_site` Revise an existing website draft.
- `stop_site_run` Stop a queued or running build or edit. Completed changes stay in the draft.
- `publish_site` Publish the current draft at its public address on request. Requires a paid plan or active trial.
- `unpublish_site` Take a published website offline on request and keep its draft. Works on any plan.
- `connect_site_domain` Connect a domain you own. This can replace records for a LOGO.com-managed domain. For external DNS, you get instructions for your provider. Requires a paid plan.
- `apply_domain_fix` After you approve the preview from the domain health check, add missing records to DNS hosted by LOGO.com. This repair never changes or removes existing records.

## Try it

- “Bring this logo I made in ChatGPT into LOGO.com for Cedar Bikes.”
- “Use my saved Cedar Bikes logo to start a private website draft for our repair shop.”
- “Make three logo concepts for Cedar & Spoke, a neighborhood bicycle repair shop.”
- “Check whether cedarandspoke.com is available and show me the results.”
- “What were my top traffic sources over the last month?”

## Troubleshooting

If the import is pending, ask for its status. If conversion fails, no logo or profile is saved. Try a clearer image or SVG. If the SVG mixes embedded images and shapes, use a flattened PNG. If the save result is uncertain, check your saved logos before trying again.

If a change is refused, check which organization you connected, your role, your plan and your access choice. If you want to make changes with a view-only connection, reconnect and choose **View and make changes**. If a design is missing, check whether it finished and was saved. Request the same generation's status before starting a new one.

See the [tool reference](https://logo.com/docs/mcp/tools), [plan limits](https://logo.com/docs/mcp/limits) and [help center](https://help.logo.com). Read the [privacy policy](https://logo.com/privacy-policy) and [terms](https://logo.com/terms-and-conditions).
