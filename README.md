# GoBloom MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoBloom&connectorUrl=https%3A%2F%2Fmcp.gobloom.me%2Fmcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gobloom-me-gobloom-mcp-1da4415c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gobloom-me-gobloom-mcp-1da4415c)


**GoBloom** is a hosted website CMS with a remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for Claude, ChatGPT, and other MCP clients. Build, design, check, and publish a professional website by chatting with your own AI assistant — GoBloom hosts it, checks safety, speed, SEO and structured data, and keeps every published version so any change can be undone.

GoBloom runs no AI of its own: your own assistant calls these 57 tools when you ask.

- **Remote MCP URL:** `https://mcp.gobloom.me/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 with PKCE (`S256`) and Dynamic Client Registration (RFC 8414 / RFC 9728) — no API keys in chat
- **Documentation:** [gobloom.me/connector](https://gobloom.me/connector)
- **Website:** [gobloom.me](https://gobloom.me)

---

## Quick Connect

### Claude (Web, Desktop, Mobile)

1. Click **[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoBloom&connectorUrl=https%3A%2F%2Fmcp.gobloom.me%2Fmcp)**, or open **Plugins -> Add -> Add custom connector** in Claude.
2. Name it **GoBloom** and paste `https://mcp.gobloom.me/mcp`.
3. Click **Connect** to sign up or sign in with your email (14-day free trial, no card required).

### ChatGPT (Business, Enterprise, Edu)

1. Open **Settings -> Integrations -> Plugins -> Add (Add MCP Server)**.
2. Name it **GoBloom**, choose **Streamable HTTP**, and paste `https://mcp.gobloom.me/mcp`.
3. Click **Authenticate** and complete sign-in.

### Claude Code

```bash
claude mcp add --transport http gobloom https://mcp.gobloom.me/mcp
```

### Cursor, VS Code, and other `mcp.json` clients

```json
{
  "mcpServers": {
    "gobloom": {
      "url": "https://mcp.gobloom.me/mcp"
    }
  }
}
```

---

## Tools (57)

Your assistant selects the right tool automatically from plain-language requests.

### Plan and build
- `save_site_plan` — Saves your site plan so later chats pick up where you left off.
- `get_site_plan` — Reads the saved site plan at the start of a chat.
- `read_old_site` — Reads up to 30 pages of an existing website to reuse copy, photos, and logo.
- `generate_site` — Builds a first draft of the whole site.
- `get_deploy_status` — Follows a build or publish job and reports progress.

### Pages and site settings
- `get_site_overview` — Reads the site map: pages, posts, forms, photos, saved copies, and schedules.
- `get_page` — Reads one page in full before editing.
- `create_page` — Adds a page from scratch, from a template, or as a copy of another page.
- `update_page` — Updates a page's sections or URL (automatically redirecting the old address).
- `delete_page` — Removes a page from the draft.
- `update_site_identity` — Sets the site name and tagline.
- `update_site_settings` — Updates navigation menus, default author, share image, social links, and structured data.
- `update_redirects` — Configures permanent URL redirects.

### Design
- `get_design_guide` — Gives your assistant GoBloom's design rules (based on the open-source Impeccable method).
- `get_brand_guide` — Reads the site's colours and fonts.
- `get_owner_design` — Reads the current custom design so small changes don't require a full rewrite.
- `apply_design` — Applies a design to the draft while preserving your copy.
- `apply_site_bundle` — Writes a full design, copy, and photos in one checked step.
- `update_site_style` — Sets site-wide CSS styling.
- `save_owner_section` — Adds or updates a custom-designed section.
- `delete_owner_section` — Removes a custom section.
- `create_try_on_previews` — Generates side-by-side preview links for proposed changes without altering the draft.
- `get_preview_snapshot` — Captures a screenshot of a preview page so your assistant can inspect its own design.
- `save_script_island` — Saves a sandboxed interactive widget (chart, demo, 3D scene).
- `get_script_island` — Reads a saved interactive widget back for edits.

### Photos and files
- `upload_image` — Uploads a JPEG, PNG, or WebP photo up to 10 MB (strips EXIF location data).
- `create_upload_link` — Creates a one-time upload link for photos or PDFs up to 20 MB.
- `set_image_alt` — Sets image alt text for accessibility and SEO.
- `search_stock_photos` — Searches free Pexels stock photos.
- `set_gated_download` — Attaches a PDF download delivered by email after a short form.
- `remove_gated_download` — Removes a gated download from a form.

### Blog and collections
- `create_collection` — Starts a blog or portfolio with an RSS feed.
- `get_entry` — Reads a single post before editing.
- `save_entry` — Creates or updates a post with text, tables, author, category, and tags.
- `delete_entry` — Removes a post from the draft.
- `update_taxonomy` — Adds, renames, or removes categories and tags with automatic redirects.

### Forms and newsletter
- `update_form` — Edits a form's fields.
- `set_form_recipients` — Sets verified email recipients for form submissions.
- `get_form_entries` — Lists submitted form messages.
- `delete_form_entries` — Deletes form submissions after preview and confirmation.
- `connect_newsletter` — Connects Brevo or Kit without putting API keys in chat.
- `check_newsletter_connection` — Verifies newsletter sign-up delivery.

### Check, publish, and undo
- `check_completeness` — Flags empty sections, sample photos, and placeholder copy before publishing.
- `publish` — Publishes the draft immediately or on a schedule, keeping version history.
- `publish_page` — Publishes a single page immediately or on a schedule.
- `publish_entry` — Publishes a single post immediately or on a schedule.
- `cancel_scheduled_publish` — Cancels a scheduled publish.
- `rollback` — Restores an earlier published version live.
- `restore_draft` — Restores the draft to an earlier saved copy.

### Domain, tracking, and scripts
- `connect_domain` — Connects a custom domain and returns the required DNS records.
- `check_domain_status` — Checks custom domain DNS and SSL status.
- `set_gtm` — Connects Google Tag Manager (with automatic cookie notice when required).
- `set_owner_scripts` — Adds custom scripts on your own domain.

### Help and housekeeping
- `set_team_access` — Grants temporary draft-only access to the GoBloom team.
- `get_team_activity` — Lists changes made by the GoBloom team.
- `report_problem` — Sends an issue or question to GoBloom support from chat.
- `health` — Checks that the MCP connection is working.

---

## Security & Privacy

- OAuth 2.1 with PKCE (`S256`) and Dynamic Client Registration (`https://mcp.gobloom.me/.well-known/oauth-authorization-server`)
- Protected Resource Metadata (`https://mcp.gobloom.me/.well-known/oauth-protected-resource`)
- Every published version is preserved with one-command rollback
- Privacy Policy: [gobloom.me/privacy](https://gobloom.me/privacy)
- Terms of Service: [gobloom.me/terms](https://gobloom.me/terms)
- Trust & Security: [gobloom.me/trust](https://gobloom.me/trust)

## Support

- Email: [support@gobloom.me](mailto:support@gobloom.me)
- Connector Reference: [gobloom.me/connector](https://gobloom.me/connector)
- FAQ: [gobloom.me/faq](https://gobloom.me/faq)
