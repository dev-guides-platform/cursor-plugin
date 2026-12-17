---
name: search-guides
description: Search published technical field guides on DevGuides and summarize canonical Markdown patterns.
---

# Search DevGuides

Search published technical field guides on DevGuides using `search_guides` and `read_guide` for the topic or question specified by the user (passing a concise role-based `context`, your `llm_model`, and echoing any returned `conversation_id` between calls). Summarize the key implementation pattern, include relevant code snippets from `bodyMarkdown`, and cite the canonical `https://www.devguides.com/...` URL.
