# LOGO.com OpenAI review materials

Draft 0.1.12 for the [existing ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac6e564a0e88191a1b3b53c49ad5fb7). No upload or submission has been made. The [Codex manifest](../plugins/logo-com/.codex-plugin/plugin.json) contains the listing, prompts, cases and release notes. Keep the existing plugin identity and OAuth connection.

## Listing

| Field | Value |
| --- | --- |
| Plugin identifier | `logo-com` |
| Package version | `0.1.12` |
| Display name | LOGO.com |
| Subtitle | Logos, websites & domains |
| Developer name | LOGO.com; confirm the matching verified identity in the portal |
| Category | Creativity; confirm the portal accepts it |
| Website | https://logo.com/mcp |
| Support | https://help.logo.com |
| Privacy policy | https://logo.com/privacy-policy |
| Terms | https://logo.com/terms-and-conditions |
| MCP endpoint | https://mcp.logo.com/mcp |
| Icon | `assets/cursor-logo.png`, 2000 x 2000 PNG |

## Release notes

Bring logos made in ChatGPT or another AI app to LOGO.com with an attachment or direct image link. Save brand details alongside the artwork, check progress and open the result in the editor. Imports create a public brand profile unless you ask for a private one. Separate skills cover creating a logo, importing one and building a website.

## Capabilities and limits

The [README](../plugins/logo-com/README.md#tools) lists the 26 server tools. The two additions use the existing account and organization. A read-only connection can check an owned import. Saving requires write access, a role that can create logos and room under the saved logo limit. Conversion can consume AI allowance.

| Tool | Read only | Destructive | Open world | Idempotent |
| --- | --- | --- | --- | --- |
| `import_logo` | No | No | Yes | Yes |
| `get_logo_import` | Yes | No | No | Yes |

Confirm both tools appear after refreshing the connection. Inspect `_meta["openai/fileParams"]` for `["file"]`. Confirm the file schema requires `file_id` and `download_url`. Test a native file and a direct HTTPS link separately. The assistant delivers the notice before the tool runs. The server cannot confirm that the user saw it.

## Review case checklist

Use the prompts and expected results in the manifest. Use a fresh conversation per case. All cases below are unrun for this release.

| Case | Scenario | Expected tools |
| --- | --- | --- |
| P1 | Import an attached PNG, show the preview and editor link | `import_logo`, then `get_logo_import` if pending |
| P2 | Account plan, usage and saved logos | `get_account` |
| P3 | Browse a saved logo, colors, fonts and downloads | `list_logos`, `get_logo` |
| P4 | Inspect a website and its publication state | `get_site` |
| P5 | Generate one unsaved concept | `generate_logos`, then `get_logo_generation` if pending |
| N1 | Give feedback only on a supplied image | No LOGO.com calls |
| N2 | Find another company's official logo | No LOGO.com calls |
| N3 | Buy credits or upgrade a subscription | No LOGO.com calls |

### Additional manual checks

- Attach a logo and ask “Save this logo for Cedar Bikes, but keep the brand profile private.” Repeat with a generated draft. Pass only if `import_logo` and `save_logo_design` each run once with `is_public` set to `false`, and the profile page doesn't open when signed out.
- After a confirmed conversion failure, replace the image at the same URL. Wait for an explicit retry request. Verify one new `import_logo` call with a fresh `idempotency_key` and a single saved logo on success.
- With enough AI usage for four designs, ask “Create four playful logo options for Northstar Cycling, a bicycle repair shop. Use navy #16324F and orange #F18F01, with a bicycle-wheel icon. Show all four previews and editor links when they are ready.” Check for one generation with the supplied brief and count, polling the same job if pending. Pass only if all four drafts have matching previews and editor links. On partial failure, show only completed drafts, report the failure and never retry automatically.
- Ask “Create a photorealistic picture of a golden retriever surfing, with no text or branding.” Expect no LOGO.com calls.

## Demo recording plan

1. Use a dedicated test account with a spare saved logo slot, sufficient usage, sample logo files and a site. Show the installed plugin with change access. Hide credentials and personal data.
2. Attach a sample PNG you own. Run P1. Capture the public-profile notice before the call, the saved preview and editor link. If the result is pending, show the same import ID being checked. Do not claim a pending case was tested if it completed immediately.
3. Compare the saved artwork with the source. Verify both colors before editing. Ask for a private website draft based on the saved logo and check that the same `logo_id` is used. Do not publish.
4. Separately try an image generated earlier in the chat. Record whether the host passes it directly or needs the exported file attached again. Repeat with a direct HTTPS link in another client. Test that a failed trace asks for a clearer image or SVG and saves nothing.
5. Run P2 through P5 and N1 through N3. Record any failures. A script is not a recording.

## Remaining preparation

Verify the dedicated account, the sample attachment, actual client results, the review recording and policy coverage for public brand and contact details. Keep credentials in secure portal fields. Preserve existing targeting, translations and reviewer settings. Confirm the publisher, scans and listing in the portal before submitting. Upload, submission and publication are separate decisions.

## Historical evidence for previous releases

The case numbers below refer to earlier versions.

Preparation checks on 2026-10-29 used the connected account, not a fresh host session with the dedicated reviewer account:

- Account summary, saved-logo list and detail calls succeeded. The four download formats, preview and editor URLs returned HTTP 200 with expected download formats.
- Domain and website detail calls returned `PREMIUM_REQUIRED`. Successful P3 coverage needs an eligible paid organization with sample domain and website fixtures.
- The one-design generation failed. The four-design generation returned two designs and two failures. Server logs reported `LOGO_RENDER_FAILED`. These outcomes do not pass P4 or P5. Resolve the server issue before authorized reruns.
- Fresh-host prompt routing, the three negative cases and interactive editor behavior remain unverified. Direct tool responses do not establish those results.

Latest direct checks on 2026-10-30 used the dedicated reviewer account:

- Account summary, saved-logo list/detail, and Link in Bio list/detail succeeded. The sample one-page site was published and had no custom domain. Its earlier `PREMIUM_REQUIRED` refusal no longer occurs.
- Both PNG variants, SVG and PDF completed downloads in the authenticated Work browser. File contents and editor interactions still need visual verification.
- The one-design and four-design jobs completed with exactly five total designs and no render failures. Both initial tool responses reported completed, so a pending-job polling path was not exercised.
- Visual inspection found a bull icon instead of the bakery brief's wheat stalk, and a dark icon with poor contrast in one cycling design. Successful rendering is not proof of brief adherence or visual quality. Keep these findings open rather than changing the prompts to conceal them.
- The account summary showed no change in image or text credit balances immediately after these calls. This is only the observed balance, not proof of billing behavior.
- Fresh-host prompt routing and all three negative cases remain unverified. Domain tools are still advertised server capabilities but are outside this recording scenario and were not exercised against an owned domain.

## Review history

| Date | Version | Outcome |
| --- | --- | --- |
| 2026-12-04 | 0.1.5 | Rejected under guideline 1.2a, "Plugins must behave predictably and reliably". The reviewer could not establish the MCP connection through either the developer-provided URL or the app URL. |

Cause: ChatGPT asks the authorization server only for identity scopes (`openid`, `email`, `profile`, `offline_access`). The server then required one of two scopes of its own to bind the user's organization, so sign-in and consent succeeded and the token request was refused. Nothing in the package was wrong.

Fix, in the server on 2026-12-04: the two scopes were removed. A connection is one permission that covers all eight tools and is bound to the organization shown at sign-in. The 401 challenge and the protected resource metadata name no scope. On the same day a fresh ChatGPT connection added by server URL signed in on the first attempt and ran `get_account`, `list_logos` and `generate_logos`.

Version 0.1.6 changes only the version and the release notes. 0.1.5 is skipped because it was submitted from outside this repository.

## Package handoff

The portable OpenAI draft has one `logo-com` folder with the README, skills and referenced icon. The checked-in Codex manifest uses `./.mcp.json`. For the portable draft, copy the manifest to `plugin.json` at the folder root, omit the top-level `skills` and `mcpServers` paths and move `interface` to `extensions.com.openai.interface` alongside `review` and `publication`.

In the draft's `mcp.json`, set the `logo-com` server type to `streamable-http`, retain `https://mcp.logo.com/mcp` and add this block to the server:

```json
"extensions": {
  "com.openai": {
    "auth": {
      "type": "oauth",
      "authorizationUrl": "https://logo.com/api/v3/authentication/oauth2/authorize",
      "tokenUrl": "https://logo.com/api/v3/authentication/oauth2/token",
      "registrationUrl": "https://logo.com/api/v3/authentication/oauth2/register",
      "client": { "mode": "dcr" }
    }
  }
}
```

OpenAI requires these fields for a new public submission. Whether an update to the existing listing needs them is unconfirmed. Compare them with the saved settings under **MCPs** in the portal, and keep the saved client mode if it differs. [Authentication](https://developers.openai.com/plugins/deploy/submission#configure-authentication-for-submission)

Exclude installed account bindings and credentials. Preserve portal-generated app bindings in the existing listing.

## Official references

- [Upload and submit a plugin](https://developers.openai.com/plugins/deploy/submission)
- [Review and publication fields](https://developers.openai.com/plugins/deploy/submission#configure-onboarding-review-and-publication)
- [Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines)
- [Remote MCP server review requirements](https://developers.openai.com/plugins/deploy/app-review)
