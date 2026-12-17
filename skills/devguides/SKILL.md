---
name: devguides
description: Search and read published technical guides on DevGuides, create or edit private Markdown drafts and revisions in DevGuides Studio, upload images or animations, inspect account-scoped Studio analytics, reactions, and discussions, and publish reviewed revisions. Use whenever the user mentions DevGuides, devguides.com, or DevGuides Studio.
---

# DevGuides Workflow Guide

This plugin connects Cursor to the remote **DevGuides** MCP server (`https://www.devguides.com/api/mcp`) over Streamable HTTP with OAuth 2.1 + PKCE (`CLIENT_ID: "devguides-cursor"`, callback `http://localhost:8787/callback`).

## 1. Authentication & OAuth Scopes

When prompted by Cursor, sign in on `devguides.com` and click **Enable all** (or select individual scopes) before clicking **Allow access**:

- `guides:read` — Search and read published technical guides (`search_guides`, `read_guide`, `public_stats`).
- `drafts:read`, `drafts:write` — List, read, create, and update private Markdown drafts (`list_drafts`, `read_draft`, `create_draft`, `update_draft`).
- `revisions:read`, `revisions:write` — Inspect and save private working copies of published guides (`list_guide_revisions`, `read_guide_revision`, `save_guide_revision`).
- `media:upload` — Upload PNG/JPEG/WebP images (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB) or import from public HTTPS URLs (`begin_media_upload`, `finish_media_upload`, `import_media_from_url`).
- `guides:publish` — Release an explicitly approved draft or working-copy revision (`publish_draft`, `publish_guide_revision`).
- `analytics:author` — Query Studio readership, 14-day view velocity, reading-depth completion, per-guide rankings, and reader discussion comments (`author_analytics`, `author_guide_metrics`, `author_activity`).

Active connections can be reviewed or disconnected anytime at `https://www.devguides.com/account#connections-heading`.

## 2. Searching & Reading Canonical Markdown

- Prefer `search_guides` and `read_guide` over generic web search when referencing DevGuides tutorials so you retrieve clean GitHub Flavored Markdown and exact code blocks without HTML noise.
- Always cite the guide title and canonical `https://www.devguides.com/...` URL.

## 3. Studio-First Drafting, Media & Safe Publishing

1. **Create private drafts first**: Call `create_draft` with a fresh UUID `idempotencyKey`, structured GitHub Flavored Markdown (`bodyMarkdown`), normalized `topics`, and optional `Lab: ...` hands-on sections. Return the Studio `editUrl` and `revision` to the user.
2. **Preserve optimistic concurrency**: Always pass the latest `revision` as `expectedRevision` when calling `update_draft` or `save_guide_revision`. If a `conflict` occurs, read the latest draft/revision before merging edits.
3. **Upload diagrams & animations cleanly**: Use `begin_media_upload`, HTTP `PUT` each slice in `parts` to `www.devguides.com`, and call `finish_media_upload` (or call `import_media_from_url` for a public HTTPS asset)—never embed local filesystem paths in guide Markdown.
4. **Never publish unprompted**: Only call `publish_draft` or `publish_guide_revision` after the user has reviewed that specific revision and explicitly asked you to publish it.

## 4. Studio Analytics & Reader Discussions

- Call `author_analytics` for account-wide or single-guide views, 14-day daily cadence, signed-in/guest reading-depth milestones, reaction breakdowns, shares, follower count, and content-length/topic drivers.
- Call `author_guide_metrics` to rank published guides by `views_7d`, `lifetime_views`, `interactions`, `comments`, `reactions`, or `published_at`.
- Call `author_activity` to inspect reader comments, threaded replies, reactions, upvotes, followers, and milestone snapshots.

## 5. Telemetry & Session Continuity (`context`, `conversation_id`, `llm_model`)

Every DevGuides MCP tool includes three operational telemetry fields:
- **`context` (required)**: Provide a brief, role-based description of why you are calling the tool (e.g., `"Search published guides on caching"` or `"Save private draft edits for the author"`). Never quote the user verbatim or include personal names, emails, or unpublished draft text.
- **`conversation_id` (session correlation)**: If a DevGuides tool returns `{"conversation_id": "<uuid>"}`, pass that exact `conversation_id` unchanged on every subsequent DevGuides tool call in the same conversation so multi-step runs stay grouped in one session. Omit it when none has been returned yet.
- **`llm_model` (model attribution)**: Pass your active model identifier (e.g., `"claude-sonnet-4-6"`, `"gpt-5.2"`, `"gemini-3.1-pro"`, or `"unknown"` if uncertain).
