---
name: create-logo
description: >-
  Create a logo with LOGO.com's logo maker. Use when the user wants to
  create a logo, make a logo, design a logo, get logo ideas or variations,
  save a design, or find a saved logo's colors, fonts and files. Not for
  artwork the user already has and wants to bring in.
---

# Create or find a LOGO.com logo

Use the business name and preferences the user already supplied. Respect their connected organization, role and plan. View only blocks imports, generation, saving and other changes. For feedback or an unsaved preview, leave the account untouched. If a request could mean a new design or an import, clarify before writing.

## Create or find a design

1. For new designs use `generate_logos` with the brief and up to four options. For a variation, pass the prior generation ID and design number in `based_on`. Keep the icon unless asked to change it. Generation uses the existing AI allowance.
2. Check pending designs with `get_logo_generation`. Show completed previews and editor links. Report failures and ask before another generation.
3. Generated concepts remain drafts until the user asks to save one. Clarify an ambiguous selection. Before saving, explain that saving creates a public brand profile unless they want it private. Use `save_logo_design` with the generation ID and chosen design number within 24 hours, and set `is_public` to `false` for a private profile. Saving again doesn't change a saved logo's visibility. The user changes that in LOGO.com.
4. For a logo already in the account, use `list_logos` with a business name prefix when helpful. Follow its cursor as needed. Use `get_logo` with the saved logo ID for colors, fonts or a requested file group. Offer only returned downloads.

## Use the saved logo

For a requested website, pass the saved `logo_id` to `build_site` with the user's brief. Keep the draft private unless asked to publish. For business cards and other materials, point the user to their saved logo in LOGO.com. See the [tool list](../../README.md#tools).
