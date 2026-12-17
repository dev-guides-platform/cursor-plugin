# DevGuides Plugin for Cursor

Connect Cursor directly to **[DevGuides](https://www.devguides.com)** (`https://www.devguides.com/api/mcp`) over Streamable HTTP MCP with OAuth 2.1 + PKCE—giving your IDE agent clean, canonical engineering field guides, Studio Markdown authoring, media uploads, and readership analytics without leaving your editor.

---

## Included Components

- **Remote MCP Server (`mcp.json`)**: Preconfigured Streamable HTTP connection to `https://www.devguides.com/api/mcp` (`CLIENT_ID: "devguides-cursor"`, desktop OAuth callback `http://localhost:8787/callback`).
- **Agent Skill (`skills/devguides/SKILL.md`)**: Teaches Cursor how to search canonical Markdown guides, draft and revise guides with `expectedRevision` optimistic concurrency, upload diagrams/animations, and query Studio metrics.
- **Safety Rule (`rules/devguides-publishing-safety.mdc`)**: Ensures drafts and working-copy edits remain private in DevGuides Studio until you explicitly approve publishing a specific revision.
- **Slash Commands (`commands/`)**:
  - `/search-guides` — Search and pull canonical DevGuides Markdown & code patterns into context.
  - `/draft-guide` — Turn workspace code or architecture notes into a private DevGuides Studio draft.
  - `/studio-analytics` — Summarize your Studio readership velocity, rankings, and reader discussions.

---

## Installation & Sign-In

### Option 1: Install from the Cursor Marketplace
1. In Cursor, open **Settings → Plugins / Marketplace** (`Cmd/Ctrl + Shift + P` → `Cursor: Open Plugin Marketplace`) and install **DevGuides**.
2. Follow Cursor’s sign-in prompt to open DevGuides in your browser.
3. Click **Enable all** (or select individual permission scopes) and click **Allow access**. *(Tip: After server updates, toggle `devguides` off and on once under **Cursor Settings → Tools & MCP** to refresh cached tool schemas.)*

### Option 2: Local Plugin Directory Testing
Clone or symlink this repository into `~/.cursor/plugins/local/devguides`, then run **Developer: Reload Window** in Cursor.

### Option 3: Manual `~/.cursor/mcp.json` Configuration
Merge the following block into `~/.cursor/mcp.json` (user-wide) or `.cursor/mcp.json` (project-scoped):

```json
{
  "mcpServers": {
    "devguides": {
      "url": "https://www.devguides.com/api/mcp",
      "auth": {
        "CLIENT_ID": "devguides-cursor",
        "scopes": [
          "guides:read",
          "drafts:read",
          "drafts:write",
          "media:upload",
          "guides:publish",
          "revisions:read",
          "revisions:write",
          "analytics:author"
        ]
      }
    }
  }
}
```

---

## OAuth Scopes & MCP Tools (18 Author Tools)

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search published guides by keyword/topic, read exact stored GitHub Flavored Markdown, and view catalog counts. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private unpublished Studio drafts and edit links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and update private Studio drafts with UUID `idempotencyKey` and `expectedRevision` protection. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url` | Upload PNG/JPEG/WebP covers & diagrams (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB), or import directly from a public HTTPS URL. |
| `guides:publish` | `publish_draft` | Publish an explicitly approved draft revision to a live canonical URL. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Inspect pending private working copies of already-published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide’s private working copy without changing the live page. |
| `revisions:read` + `guides:publish` | `publish_guide_revision` | Release an approved working-copy revision to the live guide URL. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity` | Query 7-day and 14-day views, signed-in & guest reading depth, reaction breakdowns, shares, per-guide rankings, and reader discussion comments. |

---

## Starter Prompts

- **Research:** *“Use DevGuides to find a guide about remote MCP servers and OAuth PKCE, summarize its architecture, and share its canonical URL.”*
- **Draft from Code:** *“Turn the caching middleware in this repo into a private DevGuides Studio draft with a hands-on `Lab:` section and return the Studio review link.”*
- **Studio Analytics:** *“Check my DevGuides Studio analytics, rank my published guides by interactions, and summarize recent reader comments.”*
- **Publish Reviewed Revision:** *“I reviewed revision `<uuid>` in Studio—publish that exact revision and return its public URL.”*

---

## Documentation, Support & Governance

- **Setup & Documentation:** [Connect Cursor to DevGuides](https://www.devguides.com/docs/connect#cursor) · [MCP Tool Reference](https://www.devguides.com/docs/tools)
- **Manage Connected Clients:** [Account → Connected clients](https://www.devguides.com/account#connections-heading)
- **Support:** [devguides.com/support](https://www.devguides.com/support) (`support@devguides.com`)
- **Policies:** [Privacy Policy](https://www.devguides.com/privacy) · [Terms of Service](https://www.devguides.com/terms)
- **License:** Distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`).
