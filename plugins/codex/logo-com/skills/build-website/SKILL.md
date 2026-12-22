---
name: build-website
description: >-
  Build a website with LOGO.com's website builder. Use when the user wants
  to create a website or landing page for a business, preview or change a
  draft, publish it, or find a domain name for it and connect one they own.
---

# Build a website with LOGO.com

Use the business name and brief the user already supplied. Respect their connected organization, role and plan. View only blocks building, editing, publishing and connecting a domain.

1. To change an existing site, find it with `get_site`. Don't start a new one. For a new site, call `build_site` once with the business name and brief. A saved logo is optional. When the user wants their saved branding, find it with `list_logos` and pass its `logo_id`. Building and editing use the existing AI allowance.
2. If the work is still running, check it with `get_site_run` and the same site and run IDs. Never start another build to check progress.
3. Show the finished draft with `view_site` and give the editor link. List any placeholder business details and ask for the real ones. Never invent contact details, reviews or credentials.
4. Make changes with `edit_site`. Use it to answer a question the builder left open. Edits change the draft only. A published site stays the same until the draft is published.
5. Keep the draft private until the user asks to publish. If publishing stops because of placeholder details or empty pages, say what is left. Publish them as they are only if the user agrees.
6. To find a domain name, use `search_domains`. It reserves and buys nothing. Before `connect_site_domain`, name the site and the domain, and explain that connecting a domain managed by LOGO.com replaces what that address points to now and, for a www address, also forwards the root domain to the site. Continue only if the user agrees. The site must be published to open on the domain.

If a plan or role blocks a step, report the reason returned. See the [tool list](../../README.md#tools).
