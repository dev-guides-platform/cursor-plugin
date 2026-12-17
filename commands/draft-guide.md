---
name: draft-guide
description: Turn code or architecture notes into a private Markdown draft in DevGuides Studio.
---

# Draft a DevGuides Field Guide

Turn the current engineering pattern, architecture notes, or selected code into a structured, practical GitHub Flavored Markdown field guide (including clear headings, runnable code examples, and a hands-on `## Lab: ...` section) and save it as a **private** draft in DevGuides Studio using `create_draft` with a fresh UUID `idempotencyKey`, a concise role-based `context` (without personal details or draft prose), your `llm_model`, and any active `conversation_id`. Return the Studio review link (`editUrl`) and `revision` UUID—do not publish publicly unless explicitly instructed after review.
