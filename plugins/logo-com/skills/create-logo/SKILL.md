---
name: create-logo
description: >-
  Import or upload an existing logo from ChatGPT, another AI app, an attachment
  or an image link to LOGO.com. Also use for new logo concepts, variations,
  saving a design, finding brand colors, fonts and files, or using a logo on a website.
---

# Work with a LOGO.com logo

Use the business name and preferences the user already supplied. Respect their connected organization, role and plan. View only blocks imports, generation, saving and other changes. A picture alone is not a request to import it. For feedback or an unsaved preview, leave the account untouched. If a request could mean a new design or an import, clarify before writing.

## Bring in existing artwork

1. When the user asks to import or save existing artwork, get the business name and exactly one source. Use the host's attachment as `file` or a direct HTTPS image link as `image_url`. Accept PNG, JPEG, WebP or SVG under 10 MB. If an image made in chat isn't available as a file, ask the user to attach the export or provide a direct link. Never invent file references, use a conversation URL, or repeat a signed download URL in the reply.
2. Before calling the tool, tell the user “This saves your logo to LOGO.com and creates a public brand profile. Contact details and social links you include may appear there.” If they require privacy, stop. Conversion can use AI allowance and a successful import counts toward the saved logo limit.
3. Call `import_logo` once with `business_name` and the chosen source. Include only details provided for this brand. Optional fields are `slogan`, `industry`, `colors` (up to five hex values, main first), `background_color`, `fonts` (up to ten family names), `business_description`, `brand_values`, `email`, `phone`, `website`, `address` and `socials`. Never fill in personal details from the account. Use the tool schema for nested fields. Skip questions about optional details unless needed to resolve an error.
4. For `pending`, wait `poll_after_seconds` and call `get_logo_import` with the returned `import_id`. Keep checking the same import. If the user asks for progress later, reuse that ID. Results expire 24 hours after completion. Never start another conversion to check progress.
5. For `saved`, show the returned `preview_url` and `editor_url`. Keep `logo_id` for follow-up requests. Saving is automatic. Skip preview approval and `save_logo_design`. When colors were supplied, explain that all were saved and later edits can replace colors absent from the artwork. Brand fonts guide other materials. Lettering in traced artwork stays as shapes.
6. For a failed conversion, explain that no logo or profile was saved and request a clearer image or SVG. For mixed SVG artwork, ask for a flattened PNG. If a link expired, ask for a fresh direct link or attachment. For an unsupported font, ask for a replacement or permission to omit it.
7. If the save outcome is uncertain, check the import status or saved logos first. Use a fresh `idempotency_key` only when the user requests another attempt after a confirmed failure, even if the image URL is unchanged. Never substitute a generated design or retry paid work on your own.

If an import tool is missing from this connection, say so. Do not claim success or silently route the artwork to logo generation.

## Create or find a design

1. For new designs use `generate_logos` with the brief and up to four options. For a variation, pass the prior generation ID and design number in `based_on`. Keep the icon unless asked to change it. Generation uses the existing AI allowance.
2. Check pending designs with `get_logo_generation`. Show completed previews and editor links. Report failures and ask before another generation.
3. Generated concepts remain drafts until the user asks to save one. Clarify an ambiguous selection. Before saving, explain that saving creates a public brand profile. If the user requires privacy, leave the design unsaved. Otherwise use `save_logo_design` with the generation ID and chosen design number within 24 hours.
4. For a logo already in the account, use `list_logos` with a business name prefix when helpful. Follow its cursor as needed. Use `get_logo` with the saved logo ID for colors, fonts or a requested file group. Offer only returned downloads.

## Use the saved logo

For a requested website, pass the saved `logo_id` to `build_site` with the user's brief. Keep the draft private unless asked to publish. For business cards and other materials, point the user to their saved logo in LOGO.com. Import alone creates no website or printed materials. See the [tool list](../../README.md#tools).
