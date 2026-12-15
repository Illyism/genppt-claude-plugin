---
name: create-presentation
description: Create, inspect, revise, and export presentation decks (.pptx, PDF, or slide images) with GenPPT. Use when the user asks to build a slide deck, pitch deck, board deck, or PowerPoint from notes, documents, URLs, or a topic, inspect or edit existing GenPPT decks, or export a finished deck.
---

# Create and Export Presentations with GenPPT

Use this skill when the user asks for a presentation deck, pitch deck, PowerPoint (`.pptx`), PDF slide deck, or wants to view, revise, or export an existing GenPPT deck.

Explicit user instructions always take priority over the defaults below (including slide count, aspect ratio, tone, language, and visual style).

## Inputs and Boundaries

- **Supported inputs:** A topic, brief, outline, pasted notes, existing slides in the conversation, or public `https://` URLs (`websiteUrl`, `attachmentUrls`, `referenceImageUrls`, `screenshotUrl`, `imageUrl`).
- **Unsupported inputs:** Local filesystem paths (such as `/Users/.../file.pdf`) cannot be fetched by the remote GenPPT server. Ask the user to paste the text or share a public `https://` link instead.
- **No billing or checkout:** GenPPT tools never sell subscriptions, collect payment details, or generate checkout links. If a tool returns `plan_required` or `limit_reached`, explain the account limit clearly and direct the user to `https://genppt.com/pricing` to review plans in their browser.
- **Never invent data:** Do not fabricate statistics, image URLs, or download links. Only report URLs, IDs, and slide counts returned by GenPPT tools.

## Workflow

### 1. Check account or existing decks when needed

- Call `genppt_list_decks` (with optional `search` and `limit`) when the user asks to find, open, revise, or export an existing deck.
- Call `genppt_account_status` when the user asks about their connected account, plan tier, or remaining deck allowance.

### 2. Choose the right creation path

Pick Path A or Path B based on what the user provided:

- **Path A (You already have the slide content from user notes, files, or research):**
  Call `genppt_create_slideshow` with `title`, optional `thesis`, `aspectRatio` (default `"16:9"` for presentations unless the user requests another ratio such as `"4:3"`), optional `artDirection`, and `slides[]` (`1-25` slides).
  Each slide entry requires `title`, `purpose` (the facts, numbers, and copy to show), and `visual` (layout and visual proof).
  Give slides concrete visuals when available: `slides[].screenshotUrl` for a live public webpage, `slides[].imageUrl` for a user-supplied logo or chart, or `slides[].unsplashQuery` for a real photo of a place or setting. Never invent image URLs.

- **Path B (User gave only a topic, short brief, or website URL):**
  Call `genppt_create_deck` with `prompt`, `aspectRatio` (default `"16:9"`), and optional `websiteUrl`, `attachmentUrls`, `referenceImageUrls`, and `webSearchEnabled`.
  Wait for the concept preview with `genppt_get_deck({ deckId, waitSeconds: 30 })` until `phase` reaches `concepts_ready`. Show the concept preview (`conceptPreviewUrl`) and ask the user to approve before calling `genppt_generate_slides({ deckId })`, unless the user explicitly asked for a hands-off full render.

### 3. Wait and show the finished deck

- Poll with `genppt_get_deck({ deckId, waitSeconds: 30 })` while `phase` is `drafting_concepts` or `rendering_slides`.
- Once `phase` is `ready`, present the slides (the interactive viewer renders automatically in supported hosts, and include `studioUrl` plus slide highlights in text for non-UI hosts).

### 4. Revise specific slides

- Call `genppt_revise_slides` on a `ready` deck:
  - Pass `revisions[]` (`{ slideNumber, instructions, imageUrl?, screenshotUrl? }`) to redraw specific slides with updated copy, data, or visuals, then wait with `genppt_get_deck({ deckId, waitSeconds: 30 })`.
  - Pass top-level `placements[]` (`{ slideNumber, url?, screenshotUrl?, x, y, width, height, cover? }`) only when pasting exact pixels into a bounding box without redrawing text.

### 5. Export the finished deck

- Call `genppt_export_deck({ deckId, format, sendEmail: false })` with `format`: `"pptx"`, `"pdf"`, or `"images"`.
- Return the exact `downloadUrl`, `filename`, and `studioUrl`.
- Clarify that instant `.pptx` exports contain full-slide images; for editable text boxes, tables, and charts, direct the user to open `studioUrl` in GenPPT Studio and choose **Editable PowerPoint** in the Export menu.
- If a deck fails with `phase: "error"` and the user asks to report the issue, call `genppt_submit_feedback`.
