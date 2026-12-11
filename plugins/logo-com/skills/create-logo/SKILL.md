---
name: create-logo
description: >-
  Create a logo or brand mark with colors and fonts via LOGO.com. Use when the
  user wants to create a logo, design a logo, make a logo, generate logo ideas,
  get logo colors and fonts, or create a logo for a website. Trigger phrases: "create a
  logo", "design a logo", "make a logo", "logo for my business", "logo maker",
  "brand mark", "logo colors and fonts", "logo for my website", "logo then
  website".
---

# Create a logo with LOGO.com

When the user wants a new logo or brand mark with colors and fonts (including a
logo for a website), use the LOGO.com tools in this plugin.

## Workflow

1. Use the business or brand name and style ideas already provided. Ask only for missing details needed for the brief.
2. Call `generate_logos` with that brief (up to 4 designs; uses AI credits on a premium plan).
3. If generation is pending, poll `get_logo_generation` with the returned generation ID. Report partial or failed results accurately and do not start paid replacements without the user's authorization.
4. Present the returned previews and editor links. For saved logos, resolve a real logo ID through `list_logos`, then use `get_logo` for colors, fonts, previews and downloads. Do not use an unsaved draft ID as a saved logo ID.
5. Tell the user new designs are drafts until they open one in the LOGO.com editor and save it. Full brand-kit exports are available on logo.com.

## Related tools

Account, website and domain tools are described in the [plugin README](../../README.md#tools).

## Example prompts

- "Create a logo for my coffee shop, Bean There"
- "Design a brand logo for my startup and show the colors and fonts"
- "I need a logo for my new website. Design a few options"
